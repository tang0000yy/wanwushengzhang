# 《万物生长》种子成长体感互动 — GitHub Pages 平板兼容版

## 更新原有网站

1. 下载压缩包，解压。进入解压后的文件夹，确认能看到 index.html 和 mediapipe 文件夹。
2. 打开原 GitHub 仓库（不是已经发布的 github.io 网页），进入 Code。
3. Add file → Upload files，将解压后的所有文件和 mediapipe 文件夹拖入上传区域，保持原有目录结构。不要上传 ZIP，也不要把整个外层文件夹作为子目录。如果拖放文件夹不成功，用 GitHub Desktop 保持目录结构上传。
4. 确认仓库根目录的 index.html 是本次新版，mediapipe/ 与它同级；.nojekyll 如能上传请一并上传。
5. Commit changes。原 Pages 设置保持 main / (root)，等待 Actions 部署成功。
6. iPad 用原 HTTPS 网址打开（可先无痕窗口测试，或在网址末尾加 ?v=2）。允许摄像头。首次需要从网站下载 AI 模型和 WASM；请耐心等待。

## 使用与兼容

- 摄像头、身体关键点在浏览器内处理，不上传视频。
- 识别运行资源全部同源，无需访问 jsDelivr / Google Storage；仍需要网络访问 GitHub Pages，不能将本包等同于完全离线版。
- 保留原来的 MediaPipe 0.10.14、Full 姿态模型、三人候选识别、五个成长阶段、动作塑形、观察停顿、回放和两株对比。
- iPad / 移动设备优先尝试 CPU，失败后再尝试 GPU；电脑优先 GPU，失败后尝试 CPU。平板识别最多约 18 次/秒，实际性能取决于设备。
- 演示模式新增触屏姿势与倾斜按钮，保留原键盘快捷键。
- 若识别初始化失败，页面显示具体阶段并释放摄像头，可重试，也可以使用无摄像头演示。
- 真机试课前建议先在同一台 iPad、同一校园网络上测试；本包不保证每一种旧版 iPadOS 或网络环境都能运行。
- 本地双击 HTML 可能因浏览器对 file:// 模型加载的限制不能启动摄像头。电脑本地可在本文件夹运行 python -m http.server 8000，在浏览器中打开 http://localhost:8000/。让 iPad 使用 GitHub Pages HTTPS 地址，无需本地服务器。
- 原网页的作品回放和对比保存在当前页面内存，刷新或关闭网页后不会保留。

## 文件结构

index.html
.nojekyll
README.md
mediapipe/vision_bundle.mjs
mediapipe/wasm/vision_wasm_internal.js
mediapipe/wasm/vision_wasm_internal.wasm
mediapipe/wasm/vision_wasm_nosimd_internal.js
mediapipe/wasm/vision_wasm_nosimd_internal.wasm
mediapipe/pose_landmarker_full.task
mediapipe/LICENSE、README.md、package.json（原依赖说明与许可）

第三方依赖：Google MediaPipe Tasks Vision 0.10.14，Apache-2.0。来源：官方 npm 发布包 @mediapipe/tasks-vision@0.10.14；模型来源：Google MediaPipe 官方 pose_landmarker_full/float16/1/pose_landmarker_full.task。
