# Original Music Player

仕事の集中用BGMプレーヤー。単一ファイル（`index.html`）で動作するWebアプリです。

公開ページ: https://yonishik-x.github.io/original-music-player/

## ディレクトリ構成

```
index.html          プレーヤー本体（曲データの定義もここ：TRACKS 配列が唯一の正）
audio/<曲ID>/       曲ごとの音源データ
  parts.txt         分割ファイルの一覧
  part-0, part-1…   MP3をBase64テキスト化して約900KBずつ分割したもの
tracks/             曲ごとの生成プロンプト記録（1曲1ファイル＋一覧 README.md）
generation-policy.md  BGM生成方針（ベースプロンプトと日替わりバリエーションのルール）
README.md           このファイル
```

## 収録曲

- **INTERSECTION AT DAYBREAK**（`audio/daybreak/`）— アップテンポなジャズピアノ（124 BPM、2分52秒）
- **COFFEE AND GOLD**（`audio/coffee/`）— ピアノポップ（120 BPM、2分59秒）
- **STEPS IN THE SUN**（`audio/sun/`）— ジャズピアノポップ（116 BPM、3分0秒）
- **PAPER AND PORCELAIN**（`audio/porcelain/`）— ジャズピアノポップ（108 BPM、2分54秒）
- **LOW TIDE AT TWILIGHT**（`audio/twilight/`）— アコースティック・フォーク（90 BPM、2分39秒）
- **LIGHT THROUGH THE PINE**（`audio/pine/`）— アコースティック・フォーク（100 BPM、2分58秒）
- **Seven Floors Up**（`audio/seven/`）— ジャズポップ、ピアノ＋ストリングス（112 BPM、2分58秒）
- **Sunlight Across the Grain**（`audio/grain/`）— アコースティック・フォーク＋ジャズピアノの和声感（110 BPM、2分57秒）
- **BEFORE THE GALE BREAKS**（`audio/gale/`）— シーシャンティ、短調＋重厚（116 BPM、2分57秒）
- **THE BOATMAN'S STEADY WATCH**（`audio/boatman/`）— シーシャンティ、ゆっくり版（98 BPM、2分39秒）
- **THE MORNING MOMENTUM**（`audio/momentum/`）— ジャズピアノポップス（126 BPM、2分49秒）
- **Sunlight on the Drafting Table**（`audio/drafting/`）— ジャズピアノポップス（108 BPM、2分53秒）
- **CONTINUOUS**（`audio/continuous/`）— アコースティック・フォーク（100 BPM、2分53秒）
- **THE MIDDAY LEDGER**（`audio/ledger/`）— ジャズピアノポップス＋ストリングス（116 BPM、3分0秒）
- **TIDES AND TIMBER**（`audio/timber/`）— シーシャンティ、長調（122 BPM、2分59秒）
- **The Softest Hour**（`audio/softest/`）— アコースティック・フォーク（96 BPM、2分59秒）
- **SUNDAY MORNING PACE**（`audio/pace/`）— ジャズピアノポップス＋チェロ（124 BPM、3分1秒）
- **ACROSS THE WOODEN FLOOR**（`audio/floor/`）— アコースティック・フォーク＋ハーモニカ（88 BPM、2分56秒）
- **Patterns in the Morning**（`audio/patterns/`）— アコースティック・フォーク＋バンジョー＋ハーモニカ（100 BPM、2分54秒）
- **Sunlight Across the Countertop**（`audio/countertop/`）— ジャズピアノポップス＋バンジョー（112 BPM、3分0秒）
- **SUNDAY AFTERNOON MOMENTUM**（`audio/afternoon/`）— ジャズピアノポップス＋バンジョー＋フィンガースナップ（120 BPM、2分59秒）

いずれも Gemini（Lyria）で生成したインストゥルメンタル。各曲のプロンプトと音源リンクは `tracks/` に記録。

## 曲の追加方法

1. MP3をBase64化し、約900KBずつに分割して `audio/<曲ID>/part-0`〜 に置き、一覧を `audio/<曲ID>/parts.txt` に書く
2. `index.html` の `TRACKS` 配列に1エントリ追加する（id／タイトル／説明／チップ表示／長さ／Geminiリンク）。プレイリストのUIと「このアプリについて」の曲リストはここから自動生成されるので、他の場所の編集は不要
3. `tracks/` にプロンプト記録ファイルを追加し、`tracks/README.md` の一覧に行を足す

## 音源について

音源はリポジトリ内にBase64テキスト分割で保存され、ページを開いた時点でブラウザがMP3へ復元します（オンになっている曲のみ）。再生中の追加通信はありません。

当初は Google Drive の直接リンクからストリーミング再生する方式でしたが、Driveのダウンロード用URLはブラウザが「ファイルのダウンロード」として扱う応答（Content-Disposition: attachment）を返すため、音声プレーヤーで再生できず、この方式に変更しました。

元のMP3は2026-12-27まで Google Drive のフォルダ「Focus BGM」にも保管されていましたが、2026-12-28に保存を停止し、過去分も削除しました。プレーヤー収録曲の音源は上記のとおりリポジトリ内にあります。

## 機能

- プレイリスト：ドラッグ＆ドロップで再生順の入れ替え（端末に保存）、曲ごとのオン／オフ切り替え（オフの曲は再生から除外）
- プレイリスト再生＋リピート（全曲／1曲／なし）
- ループ再生（2つの音声要素による音量クロスフェード、つなぎ目 0 / 2 / 4 / 6 秒）
- 再生・一時停止、前／次の曲、15秒戻る／15秒進む、シーク、音量、再生速度（0.85〜1.30倍）。再生まわりの操作は画面の先頭に配置
