# Franka FR3 单臂仿真

在 Ubuntu 24.04 桌面版上使用 [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) 和 [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/ros_installation/)，直接运行 [Franka 官方单臂示例](https://github.com/frankarobotics/franka_ros2/blob/v3.6.1/franka_gazebo/franka_gazebo_bringup/launch/gazebo_franka_arm_example_controller.launch.py)。只启动 Gazebo 窗口，使用无夹爪的 FR3、关节状态广播器和重力补偿控制器，无需连接真机。

以下命令使用 Bash。首次安装按顺序执行，已有本仓库的用户在第 2 步选择子模块方式。

## 1. 安装 ROS 2 和 Gazebo

```bash
sudo apt update
sudo apt install -y curl git locales software-properties-common
sudo locale-gen en_US.UTF-8
export LANG=en_US.UTF-8
sudo add-apt-repository -y universe

release=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest)
version=${release##*/}
curl -fL "https://github.com/ros-infrastructure/ros-apt-source/releases/download/$version/ros2-apt-source_${version}.noble_all.deb" -o /tmp/ros2-apt-source.deb
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
sudo apt install -y build-essential cmake ros-dev-tools ros-jazzy-ros-base \
  ros-jazzy-ros-gz ros-jazzy-robot-state-publisher ros-jazzy-joint-state-broadcaster \
  ros-jazzy-moveit-core ros-jazzy-moveit-msgs libconsole-bridge-dev

source /opt/ros/jazzy/setup.bash
if [ ! -f /etc/ros/rosdep/sources.list.d/20-default.list ]; then
  sudo rosdep init
fi
rosdep update --rosdistro jazzy
```

## 2. 获取官方源码，二选一

**已有本仓库**，在仓库根目录执行以下命令。

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

**从空目录开始**，直接从官方仓库获取相同版本。以下命令创建独立工作区，无需访问本仓库的远程地址。

```bash
mkdir -p ~/fr3_ws/src
cd ~/fr3_ws
git clone -b v3.6.1 https://github.com/frankarobotics/franka_ros2.git src/franka_ros2
git clone -b 2.9.0 https://github.com/frankarobotics/franka_description.git src/franka_description
git clone --recursive -b 0.20.5 https://github.com/frankarobotics/libfranka.git src/libfranka
git clone -b jazzy https://github.com/ros-controls/ros2_control.git src/ros2_control
git -C src/ros2_control switch --detach 9001905742627a6c179fa51ba235fe7c5f804956
git clone -b jazzy https://github.com/ros-controls/gz_ros2_control.git src/gz_ros2_control
git -C src/gz_ros2_control switch --detach b49f1ff7de1b1114356241ade5c17aeb1b509761
```

## 3. 安装单臂依赖并编译

在工作区根目录执行。官方示例控制器编译时需要 MoveIt 库。此处跳过移动底盘和相机相关依赖。

```bash
source /opt/ros/jazzy/setup.bash
packages=(
  franka_description libfranka franka_msgs franka_hardware
  franka_semantic_components franka_example_controllers
  franka_gazebo_hardware franka_gazebo_bringup gz_ros2_control
  realtime_tools joint_limits hardware_interface controller_interface
  controller_manager_msgs controller_manager ros2controlcli
)
mapfile -t paths < <(colcon list --base-paths src --packages-select "${packages[@]}" --paths-only)
rosdep install --from-paths "${paths[@]}" --ignore-src --rosdistro jazzy -y \
  -t build -t buildtool -t build_export -t buildtool_export -t exec \
  --skip-keys="franka_mobile franka_mobile_sensors realsense2_description"

CMAKE_BUILD_PARALLEL_LEVEL=2 colcon build --base-paths src --symlink-install \
  --packages-select "${packages[@]}" --parallel-workers 2 \
  --cmake-args -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF \
  -DBUILD_TESTS=OFF -DBUILD_EXAMPLES=OFF
```

## 4. 启动仿真

日后只需在工作区根目录执行本组命令。按 Ctrl+C 退出。

```bash
source install/setup.bash
export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
ros2 launch franka_gazebo_bringup gazebo_franka_arm_example_controller.launch.py \
  robot_type:=fr3 load_gripper:=false rviz:=false \
  controller:=gravity_compensation_example_controller
```

## 5. 查看运行状态（可选）

在第二个终端进入同一工作区根目录。预期两个控制器均为 `active`，且 `/joint_states` 包含七个关节。

```bash
source install/setup.bash
export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
ros2 control list_controllers
ros2 topic echo /joint_states --once
```
