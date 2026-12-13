# painting-app

Qt 6 / C++17 で作った、レイヤー式のデスクトップペイントアプリです。ラスター／ベクター／フォルダのレイヤーを混在でき、ストローク単位の Undo / Redo とサブツールプリセットを備えます。

## 特徴

- 描画コア（`src/core`）を Qt 非依存に分離し、コア単体テスト73件と、AppController 経由のスモークテストで動作を検証
- レイヤーのクリッピング・マスク・複製・ドラッグ＆ドロップでの並べ替えまで含む編集操作と、その Undo / Redo
- ComfyUI と接続する生成フィル（Generative Fill）と AI 選択を搭載

## 機能

- レイヤー: ラスター／ベクターの混在、フォルダレイヤー、クリッピング、マスク、複製・並べ替え（ドラッグ＆ドロップ対応）
- ツール: ブラシ／消しゴム／スポイト／塗りつぶし／直線／矩形選択／レイヤー移動／手のひら／ズーム
- サブツールプリセット（ブラシの硬さ・不透明度・流量・間隔・手ぶれ補正など）と、ツールプロパティパネルからの即時反映
- ストローク単位の Undo / Redo
- AI 連携: ComfyUI と接続する生成フィル（Generative Fill）と AI 選択
- ドック式ワークスペース、画像の読み込み・保存・エクスポート、クリップボードからの新規作成／レイヤー取り込み

## 技術要素

- 言語: C++17
- フレームワーク: Qt 6（Core / Gui / Widgets）、CMake
- 描画: 自前のピクセルバッファとレンダラ（`src/core` は Qt 非依存）、Skia 連携レイヤ（`src/platform/skia`）
- テスト: コア部分の単体テストとアプリのスモークテスト（`tests/`、CTest）

## 構成

- `src/core` — Qt に依存しない描画コア（レイヤー、ツール、選択、レンダリング）
- `src/app` — Qt UI とイベント処理
- `src/platform/qt` — `PixelBuffer` と `QImage` の変換層
- `tests` — コア／アプリのテスト

## ビルド

Qt 6 と CMake が必要です。Windows では補助スクリプトが使えます。

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

詳細は `docs/build.md`、実装状況は `docs/system_status.md` にあります。
