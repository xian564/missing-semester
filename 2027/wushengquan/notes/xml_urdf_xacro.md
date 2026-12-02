# XML / URDF / xacro

## 0. 一句话
> XML 是树形数据格式；URDF 用它描述机器人的 link/joint；xacro 用属性和宏
> 把重复的 URDF 模板化；gazebo_ros_control 把 URDF 里的 transmission
> 接到 ros_control 上。

## 1. 知识地图
```
XML（语法）
 └─ URDF（机器人描述：link / joint / transmission / gazebo）
     └─ xacro（property / macro / 实例化，生成 URDF）
         └─ gazebo_ros_control（transmission → ros_control → 仿真）
```

## 2. XML：只记 5 条
| 规则 | 说明 |
|---|---|
| 一个根元素 | 包住除声明外所有内容 |
| 标签必须闭合 | `<visual>...</visual>` 或 `<x/>` |
| 大小写敏感 | `<Link>` ≠ `<link>` |
| 正确嵌套 | 不能交叉 |
| 属性值加引号 | `name="base_link"` |

- **元素**：开始标签到结束标签的整体；
- **属性**：元素里的键值对，空格分隔；
- 声明 `<?xml version="1.0" encoding="UTF-8"?>` 可选。

## 3. URDF 骨架
```xml
<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">
  <material name="white"><color rgba="1 1 1 1"/></material>

  <link name="base_link">...</link>
  <joint name="wheel_joint" type="continuous">...</joint>
  <transmission name="wheel_trans">...</transmission>
  <gazebo><plugin .../></gazebo>
</robot>
```

### 3.1 link = 刚体
```xml
<link name="gimbal">
  <inertial>   <!-- 质量/质心/转动惯量 -->
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <mass value="0.1"/>
    <inertia ixx="..." ixy="0" ixz="0" iyy="..." iyz="0" izz="..."/>
  </inertial>
  <visual>     <!-- 长什么样 -->
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry><cylinder length="0.1" radius="0.05"/></geometry>
    <material name="white"/>
  </visual>
  <collision>  <!-- 碰撞箱，可放大做安全区 -->
    <origin xyz="0 0 0" rpy="0 0 0"/>
    <geometry><cylinder length="0.1" radius="0.05"/></geometry>
  </collision>
</link>
```

| 子元素 | 作用 | 注意 |
|---|---|---|
| `inertial` | 物理属性 | 惯量太小 → Gazebo 里乱飞 |
| `visual` | 外观 | 位置不要靠它调，靠 joint |
| `collision` | 碰撞 | 可比 visual 大，做安全区 |

### 3.2 joint = 连接 + 坐标变换
```xml
<joint name="gimbal_joint" type="continuous">
  <origin xyz="0.035 0 0.15" rpy="0 0 0"/>  <!-- 父→子 -->
  <parent link="base_link"/>
  <child link="gimbal"/>
  <axis xyz="0 0 1"/>
  <limit effort="1000" velocity="1000"/>
</joint>
```

**核心**：
- `origin` 是**父 link 到子 link** 的变换；
- link 之间的位置关系用 joint 的 origin 调，**不要改 visual/collision 的 origin**；
- `axis` 定义在子 link 坐标系下。

### 3.3 关节类型速查
| 类型 | 运动 | 典型用途 |
|---|---|---|
| `fixed` | 不动 | 传感器、底盘固定 |
| `revolute` | 转动，有角度限制 | 机械臂、舵机 |
| `continuous` | 转动，无限 | 车轮、风扇 |
| `prismatic` | 直线，有行程 | 升降台、CNC |
| `floating` | 6 自由度 | 无人机、水下 |
| `planar` | 平面内平移+自转 | 扫地机器人 |

### 3.4 transmission = 电机 ↔ 关节
```xml
<transmission name="gimbal_trans">
  <type>transmission_interface/SimpleTransmission</type>
  <joint name="gimbal_joint">
    <hardwareInterface>hardware_interface/VelocityJointInterface</hardwareInterface>
  </joint>
  <actuator name="gimbal_motor">
    <mechanicalReduction>1</mechanicalReduction>
  </actuator>
</transmission>
```

| 项 | 含义 |
|---|---|
| `SimpleTransmission` | 电机与关节线性缩放 |
| `EffortJointInterface` | 力矩控制 |
| `VelocityJointInterface` | 速度控制 |
| `PositionJointInterface` | 位置控制 |
| `mechanicalReduction` | 减速比：电机 n 圈 = 关节 1 圈 |

### 3.5 gazebo 插件
```xml
<gazebo>
  <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
    <robotNamespace>/</robotNamespace>
  </plugin>
</gazebo>
```
它做 4 件事：
1. 扫描 URDF 的 `transmission`；
2. 把 Gazebo 关节状态包装成 ros_control 接口；
3. 启动 `controller_manager`（可动态 load/switch）；
4. 同步仿真时钟与控制频率。

## 4. xacro：属性 + 宏
### 4.1 属性
```xml
<xacro:property name="wheel_radius" value="0.05"/>
<cylinder radius="${wheel_radius}" length="0.02"/>
```

### 4.2 宏
```xml
<xacro:macro name="default_inertial" params="mass">
  <inertial>
    <mass value="${mass}"/>
    <inertia ixx="0.1" ixy="0" ixz="0" iyy="0.1" iyz="0" izz="0.1"/>
  </inertial>
</xacro:macro>

<xacro:default_inertial mass="0.0001"/>
```
- `params` 空格分隔；
- 默认值 `param:=0.1`；
- 左右对称用 `reflect=1/-1` 乘进 origin。

### 4.3 车轮宏（最常用）
```xml
<xacro:macro name="wheel" params="prefix reflect num">
  <link name="${prefix}_wheel">
    <visual><geometry>
      <cylinder length="${wheel_length}" radius="${wheel_radius}"/>
    </geometry></visual>
    <collision><geometry>
      <cylinder length="${wheel_length}" radius="${wheel_radius}"/>
    </geometry></collision>
  </link>

  <joint name="wheel_${num}_joint" type="continuous">
    <origin xyz="0.035 ${reflect*(width/2+wheel_length/2)} 0.1"
            rpy="${-pi/2} 0 0"/>
    <parent link="base_link"/>
    <child link="${prefix}_wheel"/>
    <axis xyz="0 0 1"/>
    <limit effort="1000" velocity="1000"/>
  </joint>
</xacro:macro>

<xacro:wheel prefix="left"  num="0" reflect="1"/>
<xacro:wheel prefix="right" num="1" reflect="-1"/>
```

## 5. 最小工作流
```bash
# 1. 写 xacro
# 2. 生成 urdf
xacro robot.xacro > robot.urdf
# 3. 检查
check_urdf robot.urdf
# 4. RViz 看模型
roslaunch urdf_tutorial display.launch model:=robot.urdf
```

## 6. 踩坑清单
| 坑 | 现象 | 解法 |
|---|---|---|
| 用 visual origin 调位置 | 模型错位/碰撞不对 | 用 joint origin |
| 惯量太小 | Gazebo 里原地乱飞 | 调大 ixx/iyy/izz |
| 单位不是国际单位 | 尺寸/质量离谱 | 米、kg、秒 |
| `revolute` 没写 limit | 启动报错 | 补 lower/upper |
| transmission 的 joint 名不匹配 | 控制器找不到关节 | 与 joint name 一致 |
| 忘写 `xmlns:xacro` | xacro 解析失败 | 根元素加命名空间 |
| 标签大小写 | 解析失败 | `<link>` 不是 `<Link>` |
