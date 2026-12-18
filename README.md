# カラーマップの明るさ

カラーマップを切り替えながら、「カラーの地図」「グレースケールの地図」「明るさ（CIELAB L*）の曲線」を並べて見比べる授業用の教材です。

公開ページ: https://visualizing-jp.github.io/colormap-lightness/

## できること

- 配色の切り替え（8種）
  - 連続的：viridis、Blues、グレー
  - 分岐的：RdBu
  - 定性的：虹色（スライドと同型）、jet、turbo、tab10
- グレー化の方法の切り替え（3種）：L*（CIELAB）、輝度の近似（Rec.601）、HSLの明度
- データの切り替え：地図風の架空データ、Kovesi (2015) のテスト画像にならった検査パターン、読み込んだ画像
- 画像の読み込み：色のついた図（PNG・JPEG）を読み込むと、L*のグレーにして並べる。元の図の配色を選ぶと、色から値を推定し、viridis・Blues・グレーで描き直す。配色にない色（背景、文字、線、境界のにじみ）は空白になる。画像はブラウザの中だけで処理し、どこにも送らない
- 値を選ぶと、グレーにしたとき同じ明るさ（差が L* 3 以内）に見える場所をマゼンタで表示

## 操作

- スライダー、または地図・曲線のクリック／ドラッグで値を選ぶ
- キー 1〜8：配色、G：グレー化の方法、D：データ

## 構成

`index.html` 1枚で動きます（外部読み込みは Google Fonts の BIZ UDPGothic のみ）。

配色の色データは matplotlib 3.11 から取得しました。viridis（Stéfan van der Walt・Nathaniel Smith）、turbo（Google）、Blues・Greys・RdBu（ColorBrewer, Cynthia Brewer）、tab10（Tableau）。
