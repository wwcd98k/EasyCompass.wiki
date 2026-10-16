# Easy Compass System
Easy Compass System is a lightweight actor‑component‑based compass HUD component for Unreal Engine.
Suitable for FPS, TPS and RPG projects. Features non‑tick update logic for better performance,
supports English‑Chinese language switching, and includes a showcase demo level.

> 简介：Easy Compass System 是基于Actor Component实现的轻量化指南针罗盘组件，适用于FPS、TPS以及RPG项目。
> 具备非Tick更新逻辑提升性能，支持中英文切换，附带示例演示关卡。

---

## System Requirements
- Unreal Engine: **5.0‑5.8**
- No additional plugins required.

> 系统要求
> - 虚幻引擎版本：5.0‑5.8
> - 无需额外插件

## Installation
> This is a Content‑Only asset pack. **No .uproject file included.**

1. Download the asset zip file after purchasing on Fab.
2. Unzip the archive, you will get the `Content` folder.
3. Copy the entire `Content/EasyCompass` folder into your Unreal project’s `Content` directory.
4. Restart Unreal Editor if assets do not appear.

> 安装步骤（纯内容资产包，不含uproject工程）
> 1. 在Fab购买后下载资产压缩包
> 2. 解压，得到Content文件夹
> 3. 将 `Content/EasyCompass` 整个文件夹复制到你的项目Content目录下
> 4. 如果资源不显示，重启虚幻编辑器

## Showcase Demo Level
- Map path: `Content/EasyCompass/Demo/Maps/Showcase`
- Open this map in Unreal Editor to preview the working compass in‑game.
- You can use this level as a reference for your own integration.

> 示例关卡路径：进入`Content/EasyCompass/Demo/Maps/`下打开名称为Showcase的关卡
> 打开该关卡可以直接预览运行效果，作为集成参考。

## Integration into your Character Blueprint
1. Open your Player Character Blueprint.
2. Add the `BPC_EasyCompass` component to the component list.
3. Place your player character blueprint into any level and press Play.

> 如何集成到你自己的角色蓝图
> 1. 打开你的玩家角色蓝图
> 2. 在组件列表添加BPC_EasyCompass组件
> 3. 将玩家角色蓝图放入任意关卡中，并运行关卡即可

## Language Switch (English / Chinese)
1. Inside your Character Blueprint, select the `BPC_EasyCompass` component in the components panel.
2. In the Details panel, find the `Language ZHCN` boolean property.
3. Check the checkbox to enable Chinese UI; uncheck for English.

> 中英文切换
> - 打开人物角色蓝图，左侧组件列表选中BPC_EasyCompass组件
> - 在右侧详细面板中找到Language ZHCN并勾选即可显示中文

## Performance Note: Non‑Tick Update
- Easy Compass System does **not use Event Tick for every‑frame refresh**.
- Updates trigger only when camera rotation changes, reducing CPU overhead.

> 性能说明：Non‑Tick 非帧更新
> - Easy Compass system不会使用Event Tick每帧刷新
> - 仅在相机旋转发生变化时触发更新，降低CPU开销

## License
> This asset may ONLY be used under license purchased from Fab.com.
Downloading source files does **not** grant you any usage rights.

> 版权声明：本资产仅可通过Fab购买获取合法使用许可。仅下载文件不代表获得使用权。
