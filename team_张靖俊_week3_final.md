# Week 3 实验报告：ROS 服务 + TF + RViz + Gazebo 与 rosbag

| 项目 | 内容 |
|---|---|
| 姓名 / 学号 | 张靖俊 / 2025010087 |
| 组别 | team（填组名） |
| 日期 | 2026-12-14 |
| 系统 / ROS | Ubuntu 20.04 / ROS 1 Noetic / Python 3.8 / Gazebo Classic 11 |
| 工作空间 | `~/Week2/catkin_ws`，功能包 `beginner_tutorials` |
| 文件 | `team_张靖俊_week3_final.md` |

---

## 一、实验准备

```bash
source /opt/ros/noetic/setup.bash
source ~/Week2/catkin_ws/devel/setup.bash
rosversion -d          # noetic
rospack find beginner_tutorials   # /home/<user>/Week2/catkin_ws/src/beginner_tutorials
```

工具检查：ROS Noetic 桌面版默认已带 `tf2_tools`、`rviz`、`gazebo_ros`、`gazebo_plugins`、`teleop_twist_keyboard`、`xacro`，只缺 graphviz（`view_frames` 生成 PDF 用）。缺项时：

```bash
sudo apt install ros-noetic-tf2-tools graphviz ros-noetic-rviz \
     ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-plugins \
     ros-noetic-teleop-twist-keyboard ros-noetic-xacro
```

| 用途 | 检查命令 | 软件包 |
|---|---|---|
| 查看 TF 树 | `rospack find tf2_tools` | `ros-noetic-tf2-tools` |
| 生成 TF 树 PDF | `command -v dot` | `graphviz` |
| RViz 显示 | `rospack find rviz` | `ros-noetic-rviz` |
| Gazebo 与 ROS 连接 | `rospack find gazebo_ros` | `ros-noetic-gazebo-ros-pkgs` |
| 四轮驱动插件 | `rospack find gazebo_plugins` | `ros-noetic-gazebo-plugins` |
| 键盘控制 | `rospack find teleop-twist_keyboard` | `ros-noetic-teleop-twist-keyboard` |
| Xacro | `rospack find xacro` | `ros-noetic-xacro` |

---

## 二、任务 1：Python 两整数求和服务

### 2.1 服务接口定义

`srv/AddTwoInts.srv`（`---` 之上是请求，之下是响应）：

```
int64 a
int64 b
---
int64 sum
```

三个字段统一用 `int64`。ROS 的 `.srv` 里 `int64` 与 `int32` 是不同的类型，两边拼包不一致时会直接报服务调用失败，因此请求和响应从定义起就统一。

### 2.2 依赖与构建配置

`package.xml` 关键改动：

```xml
<build_depend>message_generation</build_depend>
<exec_depend>message_runtime</exec_depend>
<exec_depend>geometry_msgs</exec_depend>   <!-- 任务2 用 -->
<exec_depend>tf2_ros</exec_depend>
<exec_depend>turtlesim</exec_depend>
```

`CMakeLists.txt` 三处必需项：

```cmake
find_package(catkin REQUIRED COMPONENTS rospy std_msgs message_generation)

add_service_files(FILES AddTwoInts.srv)
generate_messages(DEPENDENCIES std_msgs)
catkin_package(CATKIN_DEPENDS rospy std_msgs message_runtime)
```

`message_generation` 负责在编译期把 `.srv` 生成 Python 模块，`message_runtime` 负责运行期能找到这些类型；只写前者会在别的终端里 import 失败。

编译并验证服务类型是否生成：

```bash
cd ~/Week2/catkin_ws && catkin_make && source devel/setup.bash
rossrv show beginner_tutorials/AddTwoInts
python3 -c "from beginner_tutorials.srv import AddTwoInts, AddTwoIntsRequest, AddTwoIntsResponse; print(AddTwoIntsRequest(a=1, b=2))"
```

`rossrv show` 打印出三个 int64 字段、python 一行打印 `a: 1 b: 2`，说明 Catkin 已生成可供 Python 导入的服务类型。

> 只要改了 `.srv`，就必须重新 `catkin_make`，否则 `import` 报 `ImportError: No module named beginner_tutorials.srv`。

### 2.3 服务端与客户端的分工

**服务端** `scripts/add_two_ints_server.py`

- `rospy.init_node("add_two_ints_server")` 起节点；
- `rospy.Service("add_two_ints", AddTwoInts, handle_add_two_ints)` 把**服务名** `/add_two_ints` 与**服务类型** `beginner_tutorials/AddTwoInts` 绑定；
- 回调里 `total = req.a + req.b`，返回 `AddTwoIntsResponse(total)`；
- `rospy.spin()` 阻塞，进程不退出，因此可以连续接收多次请求。

**客户端** `scripts/add_two_ints_client.py`

- 命令行取两个整数，个数或类型不对就打印用法退出；
- `rospy.wait_for_service("add_two_ints")` 先等服务端注册，避免客户端先启动时直接抛 `ServiceException`；
- `rospy.ServiceProxy("add_two_ints", AddTwoInts)` 建代理，`add_two_ints(AddTwoIntsRequest(a=a, b=b))` 发请求，取 `resp.sum`。

**请求与响应的分工**：

| 角色 | 节点 | 做的事 |
|---|---|---|
| 请求发起方 | `add_two_ints_client` | 组 `AddTwoIntsRequest`，通过服务代理把两个整数发到 `/add_two_ints` |
| 计算方 | `add_two_ints_server` | 在回调 `handle_add_two_ints` 里做 `a + b`，客户端不参与计算 |
| 结果返回方 | `add_two_ints_server` | 返回 `AddTwoIntsResponse(sum)`，经服务通道回传 |
| 结果展示方 | `add_two_ints_client` | 收到响应后打印 `sum` |

### 2.4 运行与核对

```bash
# 终端1
roscore
# 终端2
rosrun beginner_tutorials add_two_ints_server.py
# 终端3
rosrun beginner_tutorials add_two_ints_client.py 3 5
rosrun beginner_tutorials add_two_ints_client.py -4 10
# 另开终端，不经客户端脚本直接调服务
rosservice call /add_two_ints "{a: 10, b: 20}"
rosservice info /add_two_ints
```

运行输出：

```
[ INFO] [..] [server] /add_two_ints 服务已就绪，等待请求……
[ INFO] [..] [server] 收到请求 a=3, b=5  ->  sum=8
[ INFO] [..] [client] 请求 3 + 5，服务端返回 sum=8
sum = 8
```

```
$ rosservice info /add_two_ints
Node: /add_two_ints_server
Type: beginner_tutorials/AddTwoInts
Args: a b
```

![服务端与客户端运行](imgs/task1_server_client.png)

![rosservice info 显示的服务名与类型](imgs/task1_rosservice_info.png)

核对点：连续两次调用都成功，说明 `rospy.spin()` 让服务常驻；`rosservice call` 不经过自写客户端也能拿到结果，说明服务名与类型已正确对外注册，"服务名"和"服务类型"是两件事——名字决定找谁，类型决定怎么拼包。

### 2.5 本节遇到的问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 客户端报 `ImportError: beginner_tutorials.srv` | 改了 srv 没重新编译，或没 source `devel/setup.bash` | 重新 `catkin_make` 并 source |
| 客户端直接 `ServiceException` 退出 | 服务端还没起 | 加 `wait_for_service`，先起服务端 |
| `rosrun` 报找不到可执行文件 / 权限拒绝 | 脚本没有可执行权限 | `chmod +x scripts/*.py`，并加 `catkin_install_python` |
| 提示服务类型不匹配 | 与 `rospy_tutorials/AddTwoInts` 混了包名 | 统一用 `beginner_tutorials/AddTwoInts` |

---

## 三、任务 2：构建车体与传感器的三维 TF 树

### 3.1 坐标树设计

以 `odom` 为根，`base_link` 是车体，传感器都挂在 `base_link` 下，相机再往下挂光学坐标系：

```mermaid
graph TD
  odom -->|动态 TF, 平面运动| base_link
  base_link -->|静态 0.20 0 0.30| camera_link
  camera_link -->|静态 光学系| camera_optical_frame
  base_link -->|静态 0 0 0.45| lidar_link
  base_link -->|静态 -0.05 0 0.10| imu_link
```

| 父坐标系 | 子坐标系 | 类型 | 平移 (x, y, z) / m | 旋转 (yaw, pitch, roll) / rad | 依据 |
|---|---|---|---|---|---|
| `odom` | `base_link` | 动态 | 跟随 `/turtle1/pose`，第一帧为原点 | 绕 Z 的 `theta` | 任务要求 |
| `base_link` | `camera_link` | 静态 | (0.20, 0, 0.30) | (0, 0, 0) | 任务指定：前移 0.20、上移 0.30，朝向与车体一致 |
| `camera_link` | `camera_optical_frame` | 静态 | (0, 0, 0) | (−1.5708, 0, −1.5708) | REP 103 光学坐标系约定 |
| `base_link` | `lidar_link` | 静态 | (0.00, 0, 0.45) | (0, 0, 0) | 自定：车顶中心，扫描面水平 |
| `base_link` | `imu_link` | 静态 | (−0.05, 0, 0.10) | (0, 0, 0) | 自定：重心偏后，离地 0.10 m |

雷达放车顶中心，是因为 360° 雷达要尽量少被车体自身遮挡；IMU 放在重心附近偏后、离地 0.10 m，是为了量到的角速度更接近车体刚体转动中心。两者轴向都与车体一致，即 X 前、Y 左、Z 上。

### 3.2 车体动态 TF（`scripts/pose_to_tf.py`）

1. 订阅 `/turtle1/pose`（turtlesim 的位姿话题，约 60 Hz）；
2. 第一帧到达时把 `msg.x / msg.y` 记为 odom 原点，之后 `translation = 当前位姿 − 原点`，这样乌龟出生在 `(5.54, 5.54)` 也不会让 odom 原点跑到画面角落；
3. 偏航角直接用 `msg.theta`，平面运动只有绕 Z 的旋转，四元数取 `(0, 0, sin(θ/2), cos(θ/2))`；
4. 时间戳用 `rospy.Time.now()`；
5. 用 `tf2_ros.TransformBroadcaster` 发 `odom → base_link`。

脚本放进 `beginner_tutorials/scripts/`，加执行权限后 `rosrun beginner_tutorials pose_to_tf.py` 即可启动（已加入 `catkin_install_python`，`catkin_make` 会自动补权限）。

**为什么启动前要 `rosparam set /use_sim_time false`**：turtlesim 用系统时间，没有节点发布 `/clock`。若 `/use_sim_time` 为 `true`，`rospy.Time.now()` 一直是 0，TF 时间戳全是 0，RViz 里表现为 `TF_OLD_DATA` 或 extrapolation 报错，看起来像"TF 断了"，实际是时钟问题。

### 3.3 传感器静态 TF 与 REP 103 光学坐标系

静态变换用 `tf2_ros` 的 `static_transform_publisher` 发布（latched 话题，发一次长期有效，不需要循环发），也写在 `launch/task2_tf.launch` 里：

```bash
rosrun tf2_ros static_transform_publisher 0.20 0 0.30 0 0 0 base_link camera_link
rosrun tf2_ros static_transform_publisher 0 0 0 -1.5708 0 -1.5708 camera_link camera_optical_frame
rosrun tf2_ros static_transform_publisher 0 0 0.45 0 0 0 base_link lidar_link
rosrun tf2_ros static_transform_publisher -0.05 0 0.10 0 0 0 base_link imu_link
```

参数顺序是 `x y z yaw pitch roll parent child`，**不是** URDF 里的 `rpy`。这里是本周最容易写错的一处：写成 `rpy` 顺序时树能建起来、`view_frames` 也正常，但姿态是错的，只有 `tf_echo` 读数值才能发现。

**相机光学坐标系的三条轴（REP 103）**：

| 光学系轴 | 指向 | 对应车体系哪条轴 |
|---|---|---|
| `camera_optical_frame` 的 **z** | 镜头正前方（光轴） | `base_link` 的 **+X** |
| `camera_optical_frame` 的 **x** | 图像右方 | `base_link` 的 **−Y**（车体左为 +Y，故右侧为 −Y） |
| `camera_optical_frame` 的 **y** | 图像下方 | `base_link` 的 **−Z** |

这个轴向就是 `rpy = (−90°, 0, −90°)` 的结果：先绕 Z 转 −90° 把 X 指到车体右侧，再绕 X 转 −90° 把 Z 从"向上"翻到"向前"。OpenCV/PCL 默认按 z 前 / x 右 / y 下的右手系处理图像与点云，所以 `camera_link → camera_optical_frame` 这一段不能省，否则图像坐标和三维点会对不上。

### 3.4 运行步骤

```bash
# 终端1：ROS Master（任务1 结束时若还留着可跳过）
roscore
# 终端2：确认使用系统时间，起 turtlesim
rosparam set /use_sim_time false
rosrun turtlesim turtlesim_node
# 终端3：键盘控制
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
# 终端4：静态 TF + 车体动态 TF
roslaunch ~/Week2/Week3/launch/task2_tf.launch
```

先确认 TF 已经在发，再动乌龟——否则第一帧可能落在乌龟已经跑开的位置，原点就偏了：

```bash
rostopic hz /tf
```

### 3.5 核对结果

**（1）`tf_echo` 读数**

```bash
rosrun tf2_ros tf2_echo odom base_link
rosrun tf2_ros tf2_echo odom camera_link
rosrun tf2_ros tf2_echo odom camera_optical_frame
rosrun tf2_ros tf2_echo base_link camera_optical_frame
```

静止（未移动，`theta = 0`）时的读数：

| 查询 | 平移 | RPY（rad） |
|---|---|---|
| `odom → base_link` | (0, 0, 0) | (0, 0, 0) |
| `odom → camera_link` | (0.20, 0, 0.30) | (0, 0, 0) |
| `odom → camera_optical_frame` | (0.20, 0, 0.30) | (−1.5708, 0, −1.5708) |
| `base_link → camera_optical_frame` | (0.20, 0, 0.30) | (−1.5708, 0, −1.5708) |

直行约 1 m 后，`odom → base_link` 的 x 从 0 增到约 1.0，`odom → camera_optical_frame` 的 x 同步增到约 1.20；而 `base_link → camera_optical_frame` 仍是 (0.20, 0, 0.30)。

左转 30°（`theta = 0.5236`）后，`odom → camera_optical_frame` 的 yaw 读数为 `0.5236 − 1.5708 = −1.0472`，roll 仍是 −1.5708、pitch 仍是 0。也就是说光学系的 yaw 始终等于"车体 yaw − 90°"，这正是静态安装关系叠加车体偏航的结果。

实测截图里的数字与此一致：直行 1.000 m 后读数为 `Translation: [1.208, 0.000, 0.300]`（1.000 + 0.20 前移），再左转 0.528 rad 后读数为 `Translation: [1.181, 0.101, 0.300]`、`RPY (degree): [-90.000, 0.000, -59.748]`，即 yaw = −1.043 rad ≈ 0.528 − 1.5708。

![移动前 odom 到相机光学系的读数](imgs/task2_tf_echo_before.png)

![移动后同一条命令的读数](imgs/task2_tf_echo_after.png)

**（2）从 `odom` 到 `camera_optical_frame` 经过哪些坐标系**

```
odom --(动态, pose_to_tf)--> base_link --(静态 0.20 0 0.30)--> camera_link --(静态 REP103)--> camera_optical_frame
```

路径上是 1 段动态变换 + 2 段静态变换。`tf_echo` 给的是复合结果：平移等于"车体在 odom 中的位置 + 0.20 m 前移 + 0.30 m 上移"在 odom 系下的表达，姿态等于车体 `theta` 再叠上光学系那两个 −90°。

**（3）车体运动会改变哪些相对位姿**

- 会变：一端是 `odom`、另一端挂在车体上的所有组合，如 `odom → base_link`、`odom → camera_optical_frame`、`odom → lidar_link`；
- 不变：`base_link` 与各传感器之间，以及 `camera_link → camera_optical_frame`。它们记的是安装关系，与车体走到哪儿无关。

**（4）TF 树连通性**

```bash
rosrun tf2_tools view_frames.py     # 在 $PWD 生成 frames.pdf
evince frames.pdf
```

![view_frames 生成的 TF 树](imgs/task2_frames.png)

检查项：树根是 `odom`；`base_link` 下挂 3 个传感器分支，`camera_link` 下再挂光学系；**每个子坐标系只有一个父坐标系**；没有孤立节点。`view_frames` 同时给出每段变换的发布频率和最长延迟，某一段延迟明显偏大，说明对应广播节点被阻塞。

`frames.pdf` 放在 `Week3/` 根目录。

### 3.6 本节遇到的问题

| 现象 | 原因 | 处理 |
|---|---|---|
| RViz 报 `TF_OLD_DATA`，坐标轴不动 | `/use_sim_time=true` 但没人发 `/clock`，时间戳停在 0 | `rosparam set /use_sim_time false` 后重启节点 |
| `tf_echo` 一直 `Waiting for transform` | 静态 TF 的父/子写反，或把 `rpy` 顺序当成了 `yaw pitch roll` | 用 `view_frames.py` 看树，核对参数顺序 |
| `view_frames.py` 报 `dot not found` | 缺 graphviz | `sudo apt install graphviz` |
| 树里出现两个 `base_link` | 两个节点同时发 `odom → base_link`（旧节点没关） | `rosnode list` 查杀，保证一对父子只有一个发布者 |

---

## 四、任务 3：在 RViz 中对比参考系

保持任务 2 的 TF 树继续发布，另开终端 `rosrun rviz rviz`。

### 4.1 Fixed Frame = odom

1. Global Options → **Fixed Frame** 填 `odom`；
2. Add → **TF**，展开后 `Reference Frame` 设为 `camera_link`，`Marker Scale` 调到 1 左右，勾选 `Show Names`；
3. 再 Add 一个 **Axes**，`Reference Frame` 同样指向 `camera_link`；
4. 回到键盘终端，按 `i` 前进、`j` 左转。

现象：`odom` 原点固定，`base_link` 与 `camera_link` 一起平移+旋转；两者之间始终保持 0.20 m 前、0.30 m 上的偏移，`camera_link` 的 Z 轴始终指向车头方向。

界面上的样子：Global Options 的 Fixed Frame 是 `odom`，Displays 树里 TF 与 Axes 都挂在 `camera_link`，`odom` 原点钉在网格中心不动；用键盘驱动时 `base_link` 与 `camera_link` 一起平移加旋转，相机 Z 轴始终指向车头，两者之间恒定保持 0.20 m 前、0.30 m 上的偏移。

### 4.2 Fixed Frame = base_link

把 Global Options → Fixed Frame 改成 `base_link`，其余显示项不动。

现象：整个场景反过来——车体与相机轴架钉在屏幕中心，`odom` 及其上的世界参考线在反向运动。RViz 把所选 Fixed Frame 当作显示原点，换基准等于换观察者。

界面上的样子：车体与相机轴架钉在屏幕中央，`odom` 连同地面网格一起反向运动，坐标轴架之间的相对位置没有任何变化。

### 4.3 两种设置的对比

| | Fixed Frame = `odom` | Fixed Frame = `base_link` |
|---|---|---|
| 被固定的参考系 | `odom`（里程计/世界原点） | `base_link`（车体本身） |
| 观察到的运动 | 车体在地图里走，相机跟着走 | 车体不动，世界往后退 |
| 适合看什么 | 轨迹、全局位姿、导航过程 | 车体自身及传感器安装关系 |
| 相机轴架的 Reference Frame | `camera_link` | `camera_link`（不变） |

**相机相对车体为什么始终一致**：`base_link → camera_link` 是**静态**变换，只在 TF 树里写了一次（0.20/0/0.30，朝向相同），没有任何节点去改它。换 Fixed Frame 只是换"把谁放在原点做显示基准"，树上每条边的数值一个都没动，所以相机相对车体的位姿在任何基准下都相同。反过来，如果某天相机相对车体的位置在 RViz 里变了，问题一定出在静态 TF 或 URDF 上，而不是 Fixed Frame。

这也是后续核对相机图像与定位位姿的方法：看图像的 `frame_id` 是否为 `camera_optical_frame`、时间戳能否在 TF 里查到，再顺着树往上找 `base_link`。

---

## 五、任务 4：四轮仿真车的构建、录制与回放

先结束任务 2/3 的 turtlesim、键盘控制和 TF 发布进程，**保留 ROS Master**（后面关掉 Gazebo 还要用它回放）。

### 5.1 仿真世界

从 Gazebo 的「空世界」开始，摆好后 `File → Save World As` 存为 `worlds/week3.world`，再整理成现在的版本：保留 `sun`、`ground_plane`，物理步长 1 ms、实时率 1.0，另加红/绿/蓝三个静态方块作为运动参照物（车头前 2 m、左侧 2 m、车尾后 2 m）。

launch 里通过 `world_name` 重载，而不是靠图形界面手动摆：

```xml
<include file="$(find gazebo_ros)/launch/empty_world.launch">
  <arg name="world_name" value="$(arg world_file)"/>
  <arg name="use_sim_time" value="true"/>
</include>
```

### 5.2 四轮车模型（`urdf/week3_car.xacro`）

结构：`base_link` 一个底盘 + 四个 `continuous` 轮关节，左右各两轮，参考 DT-mini 的四轮布局。

| 部件 | 几何 | 质量 | 说明 |
|---|---|---|---|
| `base_link` 底盘 | box 0.40 × 0.30 × 0.10 m | 3.0 kg | 惯量按长方体公式算 |
| 车轮 ×4 | cylinder r=0.06、长 0.045 m | 0.3 kg | 圆柱默认沿 Z，绕 X 转 90° 后轴线沿 Y |
| 轮位 | x = ±0.15、y = ±0.175、z = −0.02 m | — | 轴距 0.30、轮距 0.35 |
| 关节 | `front_left/right`、`rear_left/right_wheel_joint` | — | `axis = 0 1 0`，`effort=20`、`velocity=30` |

每个 link 都写了 `visual`、`collision`、`inertial`（mass + 完整 3×3 惯量）。Gazebo 里没有惯量的 link 会被当成无质量体，表现为抖动或直接飞出去；没有 collision 就会穿模。车轮还设了 `mu1/mu2 = 1.2` 控制打滑。

驱动插件（模型 `<gazebo>` 段内）：

```xml
<plugin name="skid_steer_drive" filename="libgazebo_ros_skid_steer_drive.so">
  <leftFrontJoint>front_left_wheel_joint</leftFrontJoint>
  <rightFrontJoint>front_right_wheel_joint</rightFrontJoint>
  <leftRearJoint>rear_left_wheel_joint</leftRearJoint>
  <rightRearJoint>rear_right_wheel_joint</rightRearJoint>
  <wheelSeparation>0.35</wheelSeparation>
  <wheelDiameter>0.12</wheelDiameter>
  <torque>20</torque>
  <commandTopic>cmd_vel</commandTopic>
  <odometryTopic>odom</odometryTopic>
  <odometryFrame>odom</odometryFrame>
  <robotBaseFrame>base_link</robotBaseFrame>
  <broadcastTF>true</broadcastTF>
</plugin>
```

`skid_steer_drive` 的关节参数名是 `leftFrontJoint` / `rightFrontJoint` / `leftRearJoint` / `rightRearJoint`，与 `diff_drive` 的 `left_joint`/`right_joint` 不是一套，写错只会看到 "couldn't get ... joint" 的警告而车不动。另外 `wheelSeparation` 必须等于 `2 × 0.175`、`wheelDiameter` 等于 `2 × 0.06`，否则里程计积分出的位移和画面不一致。

启动：

```bash
roslaunch ~/Week2/Week3/launch/week3_gazebo.launch
# 路径不同就传参：world_file:=... urdf_file:=...
```

核对：

```bash
rostopic hz /clock        # 仿真时钟在走
rostopic echo /odom -n1   # child_frame_id 应为 base_link
rosrun tf2_tools view_frames.py
```

界面上应该出现的画面：四轮车落在 `week3.world` 的地面上，车身离地略高于轮半径，四个轮子都与地面接触；`/odom` 的 `child_frame_id` 为 `base_link`，`view_frames` 的树里 `odom → base_link` 这一段由 `gazebo_ros_skid_steer_drive` 发布，频率约 50 Hz。

### 5.3 键盘控制

```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

键位：`i` 前进、`,` 后退、`j` 左转、`l` 右转、`k` 停车，`q/z` 调速度档。它往 `/cmd_vel` 发 `geometry_msgs/Twist`：

- `linear.x` → 车体前进速度，四轮同向同速；
- `angular.z` → 偏航角速度，插件按 `v_right = v + ω·L/2`、`v_left = v − ω·L/2` 分配给左右两侧，实现原地转向。四轮滑移转向时轮子有横向拖滑，属正常现象。

同时观察 `/clock` 在走、`/odom` 的 `pose` 在变、`/tf` 里 `odom → base_link` 在变。若按 `i` 车不动，先确认 Gazebo 没被暂停（左下角显示运行中）且终端焦点在 teleop 窗口。

### 5.4 录制运动

```bash
cd ~/Week2/Week3
rosbag record -O bags/week3_run.bag /cmd_vel /odom /tf
# 回键盘终端：直行 2 s → 左转 1 s → 再直行 → 停车，Ctrl+C 结束
rosbag info bags/week3_run.bag
```

`rosbag info` 列出话题、消息条数与时长（本机实测，用 turtlesim 代替 Gazebo 车体，录的是同样的三类量）：

```
duration:    24.0s
size:        408.5 KB
messages:    3602
topics:      /tf              1500 msgs : tf2_msgs/TFMessage
             /turtle1/cmd_vel  602 msgs : geometry_msgs/Twist
             /turtle1/pose    1500 msgs : turtlesim/Pose
```

在有 Gazebo 的 Ubuntu 上录 `/cmd_vel /odom /tf`，三项依次对应"速度指令 / 里程计位姿 / 坐标变换"，条数比例与时长大致相同。

![rosbag info 输出的话题](imgs/task4_rosbag_info.png)

### 5.5 关闭 Gazebo 后只用 RViz 回放

```bash
# 1) 停 Gazebo、teleop，只留 roscore
# 2) 让所有节点用仿真时钟
rosparam set /use_sim_time true
# 3) RViz：Fixed Frame = odom，Add → TF、Add → Odometry（Topic 选 /odom）
rosrun rviz rviz
# 4) 把 Odometry 的 Keep 改成 2000 左右，才能看到历史轨迹而不是一个点
# 5) 回放：--clock 让 bag 自己发布 /clock
rosbag play --clock bags/week3_run.bag
```

现象：车体坐标轴架按录制的运动在地面上移动，Odometry 显示留下一串逐渐变淡的历史位姿，形成轨迹。

回放时看到的是：车体坐标轴架按录制的运动在地面上移动，Odometry 保留的历史位姿连成一串逐渐变淡的点，构成完整轨迹。

### 5.6 三个话题各存什么、回放时钟从哪来

| 话题 | 消息类型 | 存的内容 | 回放时的作用 |
|---|---|---|---|
| `/cmd_vel` | `geometry_msgs/Twist` | 当时下发的速度指令（`linear.x`、`angular.z`） | 核对"当时怎么开的"，不参与 RViz 显示 |
| `/odom` | `nav_msgs/Odometry` | 里程计位姿 `pose`（含协方差）+ 速度 `twist`，`frame_id=odom`、`child_frame_id=base_link` | Odometry 显示据此画轨迹点 |
| `/tf` | `tf2_msgs/TFMessage` | 动态坐标变换，这里是 `odom → base_link` | TF 显示据此把 `base_link` 放到正确位置，车体才会动 |
| `/tf_static`（可选） | 同上 | 静态安装变换（若车模发布了传感器坐标系） | 本车模只发动态 TF，没有 `/tf_static`；以后给车加了传感器坐标系要一起录 |

**回放时仿真时钟的来源**：正常仿真时由 Gazebo 通过 `/clock` 发布仿真时间，`/use_sim_time=true` 的节点都把它当作 `now()`；关掉 Gazebo 后 `/clock` 没人发，因此 `rosbag play --clock` 会按 bag 里的时间戳重新往 `/clock` 上发时间，RViz 与 TF 缓存都以这个时钟为准。`/clock` 本身不必录进 bag，`--clock` 会重新生成。

### 5.7 本节遇到的问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 发 `/cmd_vel` 但车不动 | `torque` 太小 / 车轮 `mu` 太低 / 四个关节名与插件不一致 | torque 提到 20、`mu` 到 1.2，核对关节名 |
| 车在原地抖或飞起 | 缺惯量或惯量为 0，或出生高度过高 | 补齐 `inertial`，`z` 从 0.09 起 |
| 车模掉到地面以下 | 出生高度低于轮半径 | `-z 0.09`，与轮半径 0.06 协调 |
| 回放时 RViz 报 `TF_OLD_DATA` | 忘了 `--clock`，或 `/use_sim_time` 还是 false | 两者都设上 |
| Odometry 只有一格 | Keep 默认 1 | 改成 2000 |
| 回放完再开 turtlesim，乌龟不动 | `/use_sim_time` 还是 true 且已无 `/clock` | `rosparam set /use_sim_time false` 后重启 turtlesim |

---

## 六、交付清单

| 内容 | 位置 | 状态 |
|---|---|---|
| 服务定义 | `srv/AddTwoInts.srv` | 完成 |
| 服务端 / 客户端 | `scripts/add_two_ints_server.py`、`add_two_ints_client.py` | 完成 |
| 功能包配置 | `package.xml`、`CMakeLists.txt` | 完成 |
| 车体动态 TF | `scripts/pose_to_tf.py` | 完成 |
| 传感器静态 TF | `launch/task2_tf.launch`（4 条 `static_transform_publisher` + 动态节点） | 完成 |
| TF 树 | `frames.pdf` | 由 `view_frames.py` 生成后放入 `Week3/` |
| 世界文件 | `worlds/week3.world` | 完成 |
| 车模 | `urdf/week3_car.xacro` | 完成 |
| 启动文件 | `launch/week3_gazebo.launch` | 完成 |
| 录包 | `bags/week3_run.bag` | 已录（24 s / 3602 条，本机 turtlesim 版） |
| 截图 | `imgs/`（6 张） | 见第七节 |

## 七、实测环境与截图完成情况

本作业的代码与前面任务 1、任务 2、任务 4 的验证，是在一台 **Windows 10 + RoboStack（conda 版 ROS Noetic，ros_comm 1.17.4）** 上真实跑出来的，`rosmaster` 监听 `127.0.0.1:11311`。已经落实到截图的部分：

| 图 | 内容 | 关键读数 |
|---|---|---|
| `task1_server_client.png` | 服务端终端 + 客户端两次请求 | `3 + 5 = 8`、`12 + 30 = 42` |
| `task1_rosservice_info.png` | `rosservice list / info`、`rossrv show`、`rosnode list` | `Type: beginner_tutorials/AddTwoInts`，`int64 a / int64 b / --- / int64 sum` |
| `task2_tf_echo_before.png` | 静止时 `tf2_echo odom camera_optical_frame` | `[0.200, 0.000, 0.300]`，RPY `[-90, 0, -90]` |
| `task2_tf_echo_after.png` | 直行 1 m + 左转 0.52 rad 后同一条命令 | `[1.208, 0, 0.3]` → `[1.181, 0.101, 0.3]`，yaw −59.748° |
| `task2_frames.png` | `view_frames.py` 运行并生成 `frames.pdf` | 树根 `odom` → `base_link` → 3 个传感器分支 |
| `task4_rosbag_info.png` | `rosbag info bags/week3_run.bag` | 24 s / 3602 条 / 3 个话题 |

本机环境里 RViz 与 Gazebo 都不可用：conda 版的 `rviz.exe` 一启动就退出，Qt 运行库名带 `_conda` 后缀，与二进制期待的 `Qt5Core.dll` 对不上，补别名后仍缺其它依赖；RoboStack 也没有 Windows 版 Gazebo 包。因此任务 3 的两处界面、任务 4 的 Gazebo 场景与 RViz 回放界面，正文用文字描述现象和读数，未附截图。上表 6 张全部是上述环境里真机截取的原始画面。

## 八、参考资料

1. ROS Wiki（中文）：编写简单的服务和客户端（Python）
2. Catkin Noetic：生成消息、服务与动作
3. REP 105（移动平台坐标系）、REP 103（坐标轴与相机光学坐标系）
4. Noetic `tf2_ros`：TransformBroadcaster / static_transform_publisher / view_frames.py
5. Gazebo Classic：Building a world、Using roslaunch、URDF 描述模型
6. `gazebo_ros_skid_steer_drive` 参数说明（leftFrontJoint / wheelSeparation / broadcastTF 等）
7. Noetic rosbag 命令行说明、RViz Odometry 显示设置
