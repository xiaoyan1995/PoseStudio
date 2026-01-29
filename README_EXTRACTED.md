# VNCCS Pose Studio - 提取的文件

这个文件夹包含了 VNCCS Pose Studio 系统的所有相关文件。

## 文件结构

### 核心代码文件
- `__init__.py` - 节点注册和 API 端点
- `nodes/pose_studio.py` - 主节点实现（3D 网格处理和姿势应用）
- `api/pose_library.py` - 姿势库 REST API
- `web/vnccs_pose_studio.js` - 前端 3D 编辑器（5211 行，Three.js 集成）
- `web/textures/skin.png` - 皮肤纹理

### 文档
- `docs/VNCCS_POSE_STUDIO_USAGE.md` - 用户使用指南
- `workflows/VNCCS_Utils Pose Studio.json` - ComfyUI 工作流示例

### 角色数据模块 (CharacterData/)
- `__init__.py`, `mh_parser.py`, `mh_skeleton.py`, `obj_loader.py`
- `mesh_processing.py`, `transformations.py`, `matrix.py`

### MakeHuman 基础数据 (CharacterData/makehuman/)
- `makehuman/data/3dobjs/base.obj` - 基础人体网格
- `makehuman/data/rigs/` - 骨骼系统文件
  - `game_engine.mhskel` - 游戏引擎骨骼
  - `default.mhskel` - 默认骨骼
  - `default_weights.mhw` - 骨骼权重
- `makehuman/data/targets/` - 变形目标（603 个文件）
  - `breast/` - 胸部变形
  - `genitals/` - 生殖器变形
  - `macrodetails/` - 宏观细节（年龄、性别、体型等）

### 姿势库 (PoseLibrary/)
包含 13 个预设姿势，每个姿势有：
- `.json` 文件 - 姿势数据
- `.png` 文件 - 预览图

预设姿势列表：
- Hi, Meditation, V Selfie, FckYou, Youga
- exercises1, exercises2
- 编号姿势: 3, 5, 6, 8, 9, 10, 11, 12, 13

## 系统功能

这是一个完整的 3D 姿势编辑系统，包含：

1. **前端**: Three.js 3D 编辑器，支持骨骼操作、灯光控制、姿势库管理
2. **后端**: Python 网格处理、骨骼蒙皮、姿势应用
3. **数据层**: MakeHuman 人体模型 + 姿势库存储
4. **API 层**: 姿势的增删改查接口

## 统计信息

- 总文件数: 约 640+ 个文件
- MakeHuman 变形目标: 603 个
- 预设姿势: 13 个
- 主要代码文件: 11 个 Python 文件 + 1 个 JavaScript 文件（5211 行）

## 提取日期

2026年1月29日
