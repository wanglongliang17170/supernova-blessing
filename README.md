# SUPERNOVA · 超新星祝福粒子行星

一个单文件、手势控制的沉浸式 WebGL 互动页面：发光的粒子超新星行星，触发爆发后粒子会依次组成祝福文字与红色爱心，随后平滑还原为超新星待机状态。

## 在线体验

- 个人域名（主）：<https://tiantiankaixin.wanglongliang.cn/>
- 备用地址：<https://tiantiankaixin.traesite.cn/>

## 功能特性

- **粒子超新星行星**：Fibonacci 球面均匀分布的 15000 粒子球壳 + 多层粒子环，带流动噪声与辉光。
- **爆发技能**：全屏闪光、冲击波、粒子爆散，以及粒子文字与爱心动画。
- **粒子祝福文字**：依次呈现 `祝` → `你` → `天天开心` → `万事如意` → `平安喜乐` → `前程似锦`，随后是红色实体粒子爱心，结束后平滑还原为超新星。
- **生成式音乐**：Web Audio API 实时合成节奏感强的纯音乐（底鼓、军鼓、踩镲、贝斯、琶音、主旋律），爆炸音效与 BGM 节拍对齐。
- **手势识别**：MediaPipe Hands 识别手掌姿态——捏拳触发爆炸、手掌转动控制视角，并带手掌骨架可视化与防误触（连续帧确认 + 冷却）。
- **多端适配**：桌面端与移动端各自独立的操作指引、响应式布局、触摸手势与安全区适配。
- **后期处理**：UnrealBloomPass 辉光 + AfterimagePass 运动拖尾（文字/爱心阶段自动降低以保持清晰）。

## 操作说明

| 能力 | 桌面端 | 移动端 |
| --- | --- | --- |
| 旋转视角 | 移动鼠标 / 手掌转动 | 单指滑动 / 手掌转动 |
| 缩放 | 鼠标滚轮（线性） | 双指捏合 |
| 触发爆炸 | 空格键 / 捏拳手势 | 双击屏幕 / 捏拳手势 |

**爆炸触发条件**

- 桌面端：按 `空格`，或开启手势后从「张开手掌 → 握拳」触发（约 0.7 阈值、连续 4 帧确认、1.2s 冷却）。
- 移动端：双击屏幕（两次轻点间隔 < 320ms 且位置相近），或开启手势后捏拳。
- 仅在超新星待机状态（`fxStarted === false`）有效；爆炸/文字/爱心序列播放中忽略触发。

## 技术栈

- Three.js（WebGL）：场景、粒子系统、自定义 GLSL 着色器、后期处理。
- MediaPipe Tasks Vision：手部关键点检测（HandLandmarker）。
- Web Audio API：生成式 BGM 与爆炸音效。
- 纯原生 HTML / CSS / JavaScript，单文件 `index.html`。

## 项目结构

```
粒子动效/
├── index.html                      # 完整应用（HTML + CSS + JS 内联）
├── README.md
├── deploy/
│   └── nginx-tiantiankaixin.conf   # 个人域名使用的 nginx 站点配置
└── .gitignore
```

## 本地运行

直接用浏览器打开 `index.html` 即可（Three.js 通过 CDN 加载）。

如需使用摄像头手势：

- 通过 `https://` 或 `http://localhost` 访问（浏览器要求安全上下文）；
- 手势资源优先加载同目录下的 `vendor/mediapipe/`，不存在时自动回退到 CDN。

页面会优先使用本地托管的 MediaPipe 资源，线上服务器已将 `vision_bundle.mjs`、`wasm/` 与 `hand_landmarker.task` 部署在 `/var/www/tiantiankaixin/vendor/mediapipe/`。

## 部署说明

当前线上部署在阿里云 ECS（`wanglongliang.cn` 所在服务器）的 nginx 上：

- 站点目录：`/var/www/tiantiankaixin`
- nginx 配置：`/etc/nginx/conf.d/tiantiankaixin.conf`（参考 `deploy/nginx-tiantiankaixin.conf`）
- HTTPS：Let's Encrypt 证书（与 `wanglongliang.cn` 共用，自动续期）
- 访问 `http://tiantiankaixin.wanglongliang.cn` 会 301 跳转到 HTTPS
- 静态资源、`.mjs`（`application/javascript`）与 `wasm` 均配置了缓存

更新页面只需替换服务器上的 `/var/www/tiantiankaixin/index.html` 并重新加载即可（静态文件无需重启 nginx）。
