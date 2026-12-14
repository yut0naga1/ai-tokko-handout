# サンプルSkills

| フォルダ | 対象 | 内容 | 動作確認 |
|---|---|---|---|
| gemini/english-reading-coach | Geminiアプリ | 英文読解のコーチ（ハンズオン3の完成例） | **未検証** |
| gemini/report-reviewer | Geminiアプリ | レポートのレビュー | **未検証** |
| gemini/paper-reading | Geminiアプリ | 論文読解 | **未検証** |
| gemini/company-comparison | Geminiアプリ | 企業比較（Antigravity版をGemini向けに書き換えた移植例） | **未検証** |
| antigravity/company-comparison | Antigravity | 企業比較資料の作成（ハンズオン5の完成例） | **未検証** |

- 形式は SKILL.md（先頭に name と description を書く）。Geminiアプリ・Antigravityともに公式ヘルプ／ドキュメントの仕様に合わせた（2026-12-08確認）。
- **教員の実機確認が済むまで「未検証」**。確認したら、この表を更新すること。

## Geminiアプリで使う
1. フォルダごと .zip にする（SKILL.md が .zip の一番上にあること）
2. Gemini → カスタマイズ → Skills → アップロード
3. 1回に1つずつアップロードする（複数まとめるとエラー）

## Antigravityで使う
- ワークスペースだけで使う：`<ワークスペース>/.agents/skills/<Skill名>/SKILL.md`
- すべてのワークスペースで使う：`~/.gemini/config/skills/<Skill名>/SKILL.md`
- 呼び出し：`/<Skill名>`、または説明文に合う依頼をすると自動で使われる

## 持ち運ぶときの注意
- Geminiアプリ版のSkillには、インターネットに接続するスクリプトを入れられない。
- Antigravity版の company-comparison は `input/` `output/` というフォルダ構成を前提にしている。Geminiアプリで使う場合は、「ファイルを読む・保存する」手順を「添付された資料を読む・回答に表で示す」に書き換える（書き換えた版が gemini/company-comparison。2つを見比べると、移植で何を変えるかが分かる）。
- GeminiアプリのSkillsとAntigravityのSkillsは自動では同期しない。
