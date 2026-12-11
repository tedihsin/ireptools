# IReptools

## 概要

IR（Institutional Research）業務におけるデータ分析や報告書の作成を効率化するため、RStudioで利用できるR Markdownテンプレートおよび関連機能を提供するRパッケージ。

現時点では、日本語の調査報告書や業務文書の作成を想定した標準PDFテンプレートを収録している。

## インストール

`pak` パッケージを利用してGitHubからインストールする。

```r
install.packages("pak")
pak::pak("tedihsin/ireptools")
```

既にインストールされている場合も、`pak::pak()` を実行することで更新できる。

- pak: https://pak.r-lib.org/

## 収録テンプレート

### PDF Report (LuaLaTeX+jlreq)

LuaLaTeXとjlreq文書クラスを利用して、日本語のPDF文書を生成するための汎用テンプレート。

#### 主な特徴

- A4サイズを基本とした報告書向けの紙面レイアウト
- jlreqによる日本語組版
- Notoフォントによる欧文・和文フォントの統一
- タイトル、見出し、段落、リスト等の書式のカスタマイズ
- 図表・数式番号のセクション単位での管理
- 通常の図表とtabularrayによる表のキャプション書式の統一
- 複数ページにわたる表の継続ヘッダのカスタマイズ
- 横置きページ、段組み、ヘッダ・フッタのカスタマイズ
- knitrおよびggplot2の初期設定
- Cairoを利用したベクター形式のグラフ出力
- カスタムLua writerによるPandocのLaTeX出力の調整

#### 設計方針

LaTeXの組版設定、Pandocの設定、カスタムLua writer、Rの初期設定を単一のR Markdownファイルに収録している。

外部のLaTeXテンプレートやLuaスクリプトを別途管理する必要がなく、文書単位で設定を変更できる。

各設定にはパラメータの役割や使用方法をコメントとして記載している。また、使用頻度の低い設定についても、必要に応じて有効化できるよう設定例を残している。

## 動作環境

### R・RStudio

R、RStudioおよびR Markdownによる文書生成環境が必要となる。

テンプレートでは、主に以下のRパッケージを使用している。

- rmarkdown
- knitr
- tidyverse
- tinytable
- kableExtra

### LaTeX

LuaLaTeXおよびjlreq文書クラスを使用する。

主にLinux上のTeX Live環境を対象として開発・動作確認を行っている。

比較的新しいLaTeXパッケージの機能を利用しているため、TeX Liveおよび関連パッケージは可能な限り新しいものを使用することを推奨する。

- jlreq: https://ctan.org/pkg/jlreq
- LuaTeX-ja: https://ctan.org/pkg/luatexja
- TeX Live: https://www.tug.org/texlive/

### フォント

標準設定では、以下のNotoフォントを使用する。

| 用途 | フォント |
| --- | --- |
| 欧文・セリフ系 | Noto Serif |
| 欧文・サンセリフ系 | Noto Sans |
| 和文・明朝系 | Noto Serif CJK JP |
| 和文・ゴシック系 | Noto Sans CJK JP |

必要なフォントを実行環境にインストールするか、テンプレート内のフォント設定を変更する。

標準設定ではスタティックフォントを使用しているが、バリアブルフォント用の設定例も収録している。

和文フォントには、Noto Sans JP / Noto Serif JPではなく、Noto Sans CJK JP / Noto Serif CJK JPを指定していることに注意する。

- Noto Fonts: https://notofonts.github.io/
- Noto CJK: https://github.com/notofonts/noto-cjk

## 使用方法

RStudioのメニューから以下の手順でR Markdownファイルを作成する。

1. `File` → `New File` → `R Markdown...` を選択する。
2. `From Template` を選択する。
3. `PDF Report (LuaLaTeX+jlreq)` を選択する。
4. 作成されたR Markdownファイルを編集する。
5. `Knit` を実行してPDFを生成する。

R MarkdownファイルのYAMLヘッダや初期設定チャンクを編集することで、文書ごとに組版設定や分析環境を調整できる。

なお、カスタムLua writerはレンダリング時に一時ファイルとして生成され、Knit終了時に自動的に削除される。`rmarkdown::render()` を直接実行した場合には、一時ファイルが残ることがある。
