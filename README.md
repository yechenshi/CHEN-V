# CHEN-V

**视频补帧 + 超分增强工具**（Windows · 本地运行 · 免费）

CHEN-V 是一款本地运行的视频画质增强工具：把低帧率视频补到 60 / 120 帧，把低分辨率视频和图片放大到最高 4K，全部在本机完成，不上传任何素材。

<p align="center">
  <img src="assets/icon.png" width="128" alt="CHEN-V logo">
</p>

## 功能特性

### 画质引擎 2.0

- **八项独立增强**，每项 0～100 自由调节，0 表示关闭：
  动漫线条、平涂净化、多尺度锐化、锐化限幅、光晕抑制、局部细节、时域降噪、去压缩块、去振铃、双尺度去色带、自然色彩
- **七套画质预设**：原画保真 / 动漫高清增强 / 动漫极致线条 / 真人自然增强 / 游戏画面增强 / 老视频高清修复 / 低码率视频修复，另有自定义模式
- **AI 修复（SCUNet）**：1× 原尺寸修复压缩损伤与噪点，不额外放大；强度控制修复结果与原画的混合比例

### 先看画质，再批量处理

- **单帧试渲染**：正式处理前先选一帧验证画质参数
- **原画对比**：拖动分割线在同一位置对照源画面与处理结果
- **100% / 200% / 400% 查看**：滚轮缩放、放大后拖动画面，看清线条和纹理
- **实时预览**：渲染过程中随时查看处理结果，可在预览与日志之间切换，任务继续运行不受影响

### 补帧与超分

- **补帧**：RIFE（4.6 / 4.18 / 4.25 / 4.25-heavy / 4.26 / 4.26-large），把低帧率视频补到 60 / 120 帧；可选 **GMFSS Fortuna Union**（光流补帧，动漫与线条画质更好，速度较慢）
- **超分**：Real-CUGAN / Real-ESRGAN（AnimeJaNai 等），最高 4K
- **一键「超分并补帧」**：单次流水线完成两步
- **帧流法**：针对动漫一拍二、一拍三素材的节奏修正，带硬切镜头保护与静态检测
- **批量队列**：多文件排队处理，进度实时显示

### 硬件加速

- NVIDIA 显卡：TensorRT 内核（需驱动 ≥ 580）
- AMD / Intel：ncnn Vulkan 内核、DirectML 后端
- 导出编码支持 NVENC / AMF / QSV 硬件编码
- 硬件解码优先使用 NVIDIA NVDEC

### 色彩与输出

- 尽量沿用源视频的色彩矩阵、范围、原色与传递特性
- 支持 10bit 输出与 BT.2020，识别 PQ / HLG 两种 HDR 传递特性
- 多格式输出：MP4 / MKV / MOV / GIF / WEBP / AVI / PNG 序列 / JPG 序列

### 任务管理

- 暂停 / 继续、批量暂停与继续
- 完成后可查看成功与失败情况，**仅重试失败项**
- 整批成功后自动关机（60 秒倒计时，可撤销；有失败项自动取消）

### 界面

- 浅色 / 深色 / 紫色 / 赛博朋克 / 科技之心 五套主题
- 壁纸库：读取本机 Wallpaper Engine 创意工坊壁纸，由本程序自己渲染（不用启动 WE）
- 多语言界面：简体中文 / 繁体中文 / English / 日本語
- 程序内下载更新：有增量补丁时可直接在程序内下载并安装

## 下载与安装

从 [Releases](https://github.com/yechenshi/CHEN-V/releases) 页面下载 `CHEN-V_Setup_v1.5.exe`，双击安装即可。安装器把文件直接释放到你选的目录，不经过系统临时目录，也不额外占用 C 盘。

> 首次运行时若使用 TensorRT，需要为本机 GPU 构建引擎（每个模型 + 分辨率组合一次，约几分钟），后续即时加载。

备用下载渠道见 [官网](https://chenshi-tools.pages.dev)，提供夸克网盘、百度网盘与完整更新日志；主站打不开时可改用 [备用站](https://chen-74900.app.workbuddy.host/?sharecode=IHUIR4BYUT)。

### 补充包：AI 加速（可选）

主包自带 CPU 版推理组件，**AI 修复装完就能用**，只是整片处理较慢。想要显卡加速（TensorRT FP16 / CUDA）需要另装补充包 `CHEN-V_AIGPU_Setup.exe`（约 2.96 GB，含 PyTorch 运行时，不随版本更新，装一次长期有效）：

1. 先装好 CHEN-V 主程序，再双击补充包，点「浏览…」选中你装 CHEN-V 的那个文件夹
2. 安装器会校验目录里有没有 `CHEN-V.exe` 和运行时，选错直接拦下；装完重启 CHEN-V
3. 打开「画质与预览」，把「AI 修复」调到 20 以上跑一次，日志里会显示「SCUNet 实际推理：TensorRT FP16」或「CUDA FP32」

补充包只往已有目录里合并文件，不写注册表、不建快捷方式、不动你的设置。

### 补充包：GMFSS Fortuna Union（可选）

GMFSS 走 PyTorch 推理，光运行时就有 4.2 GB，所以没跟主包放在一起。需要的话单独下载 `CHEN-V_GMFSS_Setup.exe`（约 2.79 GB，不随版本更新，装一次长期有效）。装完重启 CHEN-V，「补帧模型」下拉框里就会出现 **GMFSS Fortuna Union**。

速度参考（RTX 5060 Laptop，1080p fp16）：每帧约 1.0 秒，显存约 2.8 GB。要求 NVIDIA 显卡 + 驱动支持 CUDA 12.8；不装该组件不影响 RIFE 补帧。

## 系统要求

- Windows 10 / 11（64 位）
- 显卡：NVIDIA（TensorRT 加速）/ AMD / Intel 核显（ncnn Vulkan）
- 显存建议 4 GB 以上（超分 4K 建议 8 GB）

## 许可

**本软件为闭源软件，保留所有权利（All rights reserved）。**

- 允许免费下载、安装并用于个人或商业项目
- 允许在保留原始出处的前提下转载下载链接
- **禁止**反编译、反汇编、逆向工程或提取其中的代码与资源
- **禁止**二次打包、改名后重新发布，或用于收费转卖
- 源代码不对外公开

完整条款见 [LICENSE](LICENSE)。

内嵌的第三方组件（Real-ESRGAN、Real-CUGAN、RIFE ncnn、GMFSS Fortuna（98mxr，MIT）、FFmpeg、VapourSynth、TensorRT 等）各自遵循其原始许可，著作权归原作者所有。

## 更新与公告

- 程序内「官网更新」页可一键检查新版本、查看作者公告
- 更新源：官网后台（主）+ GitHub Releases（版本号）+ 仓库根目录 `announce.json`（公告）

## 反馈与交流

- GitHub Issues：[提交问题](https://github.com/yechenshi/CHEN-V/issues)
- 哔哩哔哩主页：[作者主页](https://b23.tv/X2FYRsA)
- QQ 交流群：1130651819（程序内「加入聊群」可扫码）

## 致谢

感谢以下开源项目，本项目的超分与补帧能力建立在这些工作之上（模型与算法版权归各原作者所有）：

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)（Xintao Wang 等）
- [Real-CUGAN](https://github.com/bilibili/ailab)（bilibili 人工智能实验室）
- [RIFE](https://github.com/hzwer/ECCV2022-RIFE) / [rife-ncnn-vulkan](https://github.com/nihui/rife-ncnn-vulkan)
- [ncnn](https://github.com/Tencent/ncnn)（腾讯）
- [FFmpeg](https://ffmpeg.org/)
- [VapourSynth](https://www.vapoursynth.com/) / [vs-mlrt](https://github.com/AmusementClub/vs-mlrt)
- [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt)
