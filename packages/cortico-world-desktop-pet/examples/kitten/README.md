<!-- Owner: web/kitten/figure.js; web/kitten/face.js; web/kit/body.js; web/figure-frame.js -->

# 哈基米桌宠

Q 版二头身猫娘（角色原设 ZipZipPipe（胖次狐）），和 Coo 一样侧身朝右站，转身时整组水平镜像。
哈基米是一个形象包（`web/kitten/figure.json`），身体由 kit（`web/kit/body.js`）驱动，形象包负责绘制与局部弹簧物理。

在本包目录运行 `node examples/kitten/serve.mjs`，打开终端输出的地址（默认端口 4319）；可在地址后加 `?scheme=<id>` 指定初始配色。
真实桌宠里在装扮页（`/dress`）最上面一行「形象」选择「哈基米」，配色在下面一行，配置存在 `skin.figure` 和 `skin.scheme`。

## 配色

形象包只有配色一个维度（`axes` 里的 `scheme`，没有服装维度）：

| id | 名称 | 强调色 |
|---|---|---|
| `original` | 原版 | `#7b6cf6` |
| `deepseek` | DeepSeek | `#4D6BFE` |
| `gemini` | Gemini | `#4285F4` |
| `claude` | Claude | `#D97757` |
| `chatgpt` | ChatGPT | `#303030` |

几何与锚点全部共用，原版贴图在 `tex/`，其余配色的 31 张带色分件贴图在 `schemes/<id>/tex/`。
`accent` 给睡眠 z、倾听弧线和思考泡泡上色。`figure.setScheme(id)` 预载目标配色贴图后重建 SVG 分件组，新组先插在旧组下方绘制 3 帧再移除旧组，避免图片尚未解码完成时闪空；`figure.preload()` 预载全部配色贴图。

## 构成

- `web/kitten/figure.js`：模型入口。`createKittenFigure(base, opts)` 返回供 kit 使用的 `figure` 对象（暴露 `draw`、`groupTilt`、`gestures`、`setScheme`、`scheme`、`schemes`、`colors`、`extent`、`hits`、`anchors`、`preload`、`dispose`、`model`），`createKittenBody(base, opts)` 是 `figure.json` 指向的沙箱入口，委托给 `opts.kit.createBody`。不使用 WebGL `rig.js`，直接将分件贴图作为 SVG `<image>` 挂入 `petG`，按 1086×1448 母版坐标（鞋底中点 `(622, 1352)` 映射到桌宠坐标 `(128, 256)`，缩放 `0.19`）做整体与分件变换。
- `web/kitten/face.js`：五官绘制（SVG 遮罩与裁剪）。常态睁眼由眼白、虹膜、高光、上睫毛和双眼皮折痕分层组合，闭眼沿 `model.json` 拟合的二次曲线 `lidFit`/`rimFit`（上睑占 64%、下缘占 36%）合拢；视线移动只移虹膜和高光，高光随表情缩放、颤动或变淡并在半闭眼时被上睑压到虹膜中线以内。开心、闭眼、挤眼、爱心、晕、惊讶以及生气、认真、难过、担心、犯困、思考的眼部使用整张贴图；眉毛随表情平移、倾斜、翻转并在刘海上方以 0.55 透明度叠画一层；说话或打哈欠时嘴部切到张嘴贴图，其余按表情选用贴图或二次贝塞尔描线。
- `web/kitten/model.json`、`tex/`、`schemes/`、`thumbs/`：分件与五官的母版矩形、`dizzy` 旋转枢轴、上下眼睑拟合曲线、描线嘴颜色与配色表。

部件从后到前为：后发（`hair-back`）、尾巴（`tail`）、远侧手臂（`arm-far`）、远侧腿（`leg-far`）、近侧腿（`leg-near`）、站姿裙子（`skirt`）、上身（`torso`）、坐姿下半身（`skirt-sit`）、近侧手臂（`arm-near`）、头部组（脸、五官、近/远侧猫耳、呆毛、近侧发髻、刘海、刘海上的半透明眉毛、星形发饰、头顶符号）以及招手时盖在头发前的近侧手臂副本。

头、后发（含发髻）、裙摆、裙撑、双臂、尾巴、双耳和呆毛各有一个弹簧。猫耳随表情贴后或竖起，并隔几秒随机抽动一次，近侧耳角度限制在 `[-28°, 0°]` 以防边缘露出后发。坐下到半程时站姿裙与双腿切换为 `skirt-sit` 并伴随轻微压扁；过渡期间双腿从鞋底向上压扁。点头、摇头、招手、鞠躬由形象包自己绘制（`gestures`），整组倾斜（`groupTilt`）在腾空、被拎起、落地、下蹲和跳舞时完整作用，跑步保留 0.67，其余保留 0.22。

形象包的目录结构、词表、沙箱契约与音频规则见 [examples/whale/README.md](../whale/README.md) 和包根目录 [README.md](../../README.md)。
