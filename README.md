# Moonwake · 七音湖面

**[▶ 点亮七盏灯 · Play Moonwake ↗](https://zkx835.github.io/moonwake/)**

轻点湖面七次，或在键盘上按 2、5、7、6、4、5、2。

Tap the lake seven times or play 2, 5, 7, 6, 4, 5, 2 on the keyboard.

Compose a seven-note phrase with floating lanterns in a browser-based audiovisual sketch.

在湖面点下七个音符，听它们组成一小段旋律。每次选择都让画面出现变化，让第一次接触音乐的人也有清晰的结束点。

![Moonwake · 七音湖面 · local preview](docs/preview.png)

## 本地运行 / Run locally

Modern browser · Canvas · Web Audio · optional Python 3

```sh
python -m http.server 8080 --bind 127.0.0.1
```

下载并打开 [index.html](index.html)。试试依次按 **2、5、7、6、4、5、2**，听完后选择重播或重新创作。输入时按退格键可撤回上一个音。

Open the downloaded HTML file and try **2, 5, 7, 6, 4, 5, 2**. Use Backspace while composing. After the seventh note, listen to the phrase and replay it or start over.

## How it works

Canvas draws the scene. Keyboard or pointer input drives note selection and Web Audio playback. A lake background is embedded in the HTML file.

## 验证范围 / Verification

已验证键盘输入与七音后的回放状态。

Seven keypresses reached the playback state in Chrome.

## 已知限制与下一步 / Limits and next steps

每段固定七个音，刷新后不会保留旋律。下一步计划加入旋律保存和可替换背景。

Each phrase lasts seven notes and resets on refresh. Next steps include saving phrases and switching backgrounds.

## 开发与来源 / Development and credits

本项目采用 AI 辅助开发。截图或视频帧来自本地运行，展示数据仅用于演示。

AI coding tools assisted development. The preview comes from a local run with demo content.

湖面背景由 Codex 中的图像生成工具为本项目生成，已内嵌在页面里。灯笼、船和水面动效由 Canvas 绘制，音符由 Web Audio 实时合成。

The lake background was generated for this project with an image generation tool in Codex. Canvas draws the lanterns, boat and water effects. Web Audio synthesizes notes at runtime.
