# Claudeへの作業案内

このフォルダーは **ごちゃまぜモンスターの正本**です。作業開始時に `HANDOFF.md` を読んでください。

- リポジトリ: https://github.com/tatsuya0726/wordbound-realms
- 公開URL: https://tatsuya0726.github.io/wordbound-realms/
- このPCの作業先: `C:\Users\god03\lexi-quest-improvements`
- `words-and-wilds-rpg` は別版。今回の作業先ではありません。
- `C:\Users\god03\WordboundRealms` は同じリポジトリの古いローカルコピー。そちらで作業しないでください。

## 継続する方針

英語学習とHD-2D風の見た目を保つ。横画面を主対象とし、探索は全画面、戦闘は領域を分ける。少年・キキ（クリーム色）・ネネ（白銀色）の現在のデザインを基準にする。

ブラウザ用のHTML/JavaScriptプロジェクトです（描画は2Dキャンバス。Three.jsは2026-11-10から読み込んでいません）。Unityプロジェクトではありません。エンジン変更・全面書き直しは現在の依頼に含まれません。

例外として、比較用の **Godot試作版** が `godot-src/`（ソース）と `godot/`（Web書き出し、URLは `/godot/`）にあります。本編とは独立しており、セーブは読み取りのみです。詳細は `HANDOFF.md` の「Godot試作版」。

公開URLと localStorage の `wordbound-realms-v1` を維持し、既存のセーブ・素材・英語問題を保持してください。公開前に必要な回帰検証を実行し、GitHub Pagesの公開完了と公開版を確認してください。

引き継ぎ時点の実装済み内容・既知の制限・テスト手順は `HANDOFF.md` にあります。資料の実装基準コミットは `940be77` です。作業前に現在の `git status` と `git log` を確認し、以後の変更を上書きしないでください。

## ゲーム作りの前に読む

新しい遊びの企画や、遊びの内容を変える改修を始める前に、次のガイドの最新版を取得して全文を読む。不具合の修正や文言の直しだけなら不要。

https://raw.githubusercontent.com/tatsuya0726/game-dev-guide/main/README.md

- 使う仕掛け1〜3個と理由を短く伝えてから作り始める。
- 取得できないときは、読めたことにせず所有者に伝える。
- 参考資料であり、所有者のその回の指示と、このリポジトリの仕様・引継ぎ・既存の決まりを優先する。
