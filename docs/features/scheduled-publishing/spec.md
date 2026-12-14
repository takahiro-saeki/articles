# 日本語・英語記事の予約公開

- 機能ID: scheduled-publishing
- 対象: 個人リポジトリ takahiro-saeki/articles
- 最終確認日: 2026-12-14 18:30 JST
- 比較基準: main c393e18960b3712b655e01a646aea44aafeb2efb
- 変更ブランチ: codex/weekly-zenn-qiita
- Plane: [articles (ART)](https://app.plane.so/hiro-work/projects/d4c06eb2-dcab-4871-a8ff-53e3a5427398/issues/)。2026-10-08のユーザー依頼でhiro-workに作成。[運用Wiki](https://app.plane.so/hiro-work/projects/d4c06eb2-dcab-4871-a8ff-53e3a5427398/pages/3dbae505-c466-448f-9122-8611396127b4)へ同期・読み戻し確認済み。

## 現在の設定

10/17から毎週土曜1本をZenn、それ以外の日をQiitaにする。日本語1本/日、09:00 JSTが目標。10/8の変更時点の残り68本をZenn9本・Qiita59本として12/14まで配置した。Zenn未公開4本を10/8〜10/11にQiitaで回復し、既存のdev.to IDを使ってcanonicalを更新する。

予約表は `schedule/publishing-schedule.json`、頻度・アカウントは `schedule/publishing-policy.json`。本文と翻訳の180ファイルは移行前と同一で、13本の日本語frontmatterと配置をQiita形式へ変えた。以前公開された日本語記事は移動しない。

## 実行と完了判定

1. default branchのGitHub Actionsが当日の1組を選択する。手動日付指定は将来の公開を拒否し、dry-runではAPI呼出し・ファイル書換えをしない。
2. Zennは土曜・初回10/17以降・同日未公開・前回実公開から24時間以上を確認してpublished:trueを準備し、先にGitへpushする。週1本は予約日の7日間隔と土曜限定で守る。24時間は追加の制限であり、Zennが公表する具体的な上限件数を意味しない。
3. Zennの認証なし公開ページのstatus、title、path、publishedAtを確認する。403や下書きプレビューは成功としない。Qiitaは日本語を作成し、IDを保存してから公開APIの本文・タイトル・private:falseと公開ページを照合する。
4. 日本語を確認した後、英語を公開する。既存IDがあればGETで本文・タイトル・canonicalを照合し、違う場合はPUTで同じIDを更新する。新しい英語版だけPOSTする。
5. 英語の公開APIと実ページを確認し、`schedule/publication-state.json`へverifiedを記録する。frontmatterだけで成功扱いにしない。確認状態から制作進捗表と候補一覧の公開確認欄も再生成する。
6. 部分失敗時も受信済みIDと状態をGitへ保存する。日英のAPI成功が、Git保存まで原子的に保証されるわけではない。

## 失敗と再試行

通常のQiita同期workflowと予約投稿workflowは同じconcurrency groupで直列化し、同時のメタデータ保存を避ける。checkoutは起動イベントのSHAではなく実行開始時の最新ブランチを取得し、待機中に先行workflowが保存したメタデータを含める。

同じworkflow内で最大3回、30秒・60秒待って再試行する。失敗はActions上のfailureとなる。Zennの公開要求中に403/404が継続する場合はpublished:falseへ戻し、平日の他記事のpushで再び公開要求されることを防ぐ。解除前にもう一度実ページを読み、公開済みになっていれば非公開へ戻さない。通信障害や503など公開状態を確定できないときはフラグを変えず、未確認として失敗を残す。

失敗・未確認のZennが残る間は別の記事を開始しない。同じ日付の公開要求は次の土曜に手動再試行できる。公開済みの本文確認と英語の回復は曜日に依存しない。失敗により土曜の枠がずれた場合、後続の予約は再調整が必要で、自動で別記事へ飛ばさない。

API成功後に応答自体を失った場合はIDが保存できないため、再試行前に公開先を調べる必要がある。Git push失敗時にもrun logと保存済みメタデータを確認する。ZennのHTML構造変更やGitHubの予約遅延は失敗要因として残る。週1本でもZenn側の公開を保証するものではない。

## Planeと日次点検

全体の運用は [ART-1: 90本の日英記事を予定日どおり公開し、両言語の実公開を確認する](https://app.plane.so/hiro-work/browse/ART-1/) で管理する。10/8のT09公開後に残る67本（Zenn9・Qiita58）を、ART-2〜ART-68へ1組1チケットで登録した。各チケットの開始日・期日はGitの公開予定日と一致する。原稿は完成済みだが、公開チケットはTodo。日英の実公開URL、canonical、確認日時、Actions runを根拠に残した後でDoneにする。全体チケットは全90組の実公開を確認してから完了する。

個別のID・slug・期日とPlaneページの対応は [plane-tracking.json](plane-tracking.json) に保存する。予約の正本は引き続きGitで、Planeは運用の一覧と記録に使う。予定変更時は両方を更新する。ポイント管理はこのProjectで未設定のため、Work Pointsは新設しない。

このチャットの定期実行「記事公開の点検・回復」（automation ID: `automation`）で、GitHub Actionsとは別に当日分と期限超過分を確認した。12/14の全90組の照合をもって定期点検を終了する。

- 実行中のrunがある場合は重複起動しない。
- 未開始・失敗時は公開先と既存IDを確認し、対象の予約日で既存workflowを1回再実行する。過去のQiita未公開や英語・canonicalだけの失敗も既存IDを使って回復する。
- 未来日の先行公開、土曜以外のZenn新規公開、週1本制限の解除はしない。回復できない場合は失敗と後続への影響を記録・通知する。
- 通常成功や変化なしでは通知せず、新たな未公開、回復、ユーザー対応が必要な事項、全90組の完了を通知する。

GitHub Actionsの予約実行には遅延があるため09:00は目標時刻である。追加した定期点検はローカル実行で、PCとCodexアプリの起動が必要（[公式の実行条件](https://learn.chatgpt.com/docs/automations?surface=app)）。投稿自体はGitHub Actionsで動く。定期点検は10/8の18:37・22:35 JST、10/9の18:35 JSTに実行と公開照合を確認した。設定上の点検時刻と実際の確認時刻は区別して記録する。

## 検証と配信（実施記録）

- 実装: main反映済み（初回2ecfa9a、結果反映2a88b12、待機ジョブのcheckout修正1827ba3）。再実行37710179409でメタデータ保存まで確認。
- 検証: publisherの12ケース、90組dry-run、180本文・タイトル不変、frontmatter・canonical・タグ数・コードフェンス・重複・予約日を照合。
- 配信: 予約workflowはactive。10/8のQiita公開と既存英語版canonical更新をworkflowの公開API照合とログアウト状態のブラウザで確認済み。週1回のZennは10/17・10/24・10/31・11/7・11/14・11/21・11/28・12/5・12/12の公開を確認した。12/13・12/14のQiitaとdev.toも公開済み。
- Webアプリ画面・iOS・Android・Cloudflare構成: 対象外。
- 検証結果・実公開URL: [移行記録](../../../production/2026-09/scheduling/weekly-zenn/README.md)。

### 2026-10-09の公開確認

T40「Durable Objectsへデータを分ける前に、D1の横断クエリを棚卸しする」は、[Qiita](https://qiita.com/hiro123/items/31e50190423c94e787f6)で12:18:54 JSTに公開された。09:00目標から3時間18分54秒遅れた。[既存英語版](https://dev.to/hirodeath/inventory-cross-room-queries-before-moving-d1-data-into-durable-objects-3oh3)はID `4794156`、10/4の初回公開日時を維持し、10/9 12:18:56 JSTにcanonicalを上記Qiita URLへ更新した。英語の新規投稿ではない。

[公開run 37878689199](https://github.com/takahiro-saeki/articles/actions/runs/37878689199)と[再確認run 37891443141](https://github.com/takahiro-saeki/articles/actions/runs/37891443141)はいずれも成功。18:35 JSTの点検で、main `e10d90c`の日英原稿と公開APIの本文・タイトル・著者が一致し、認証なし実ページがHTTP 200であること、英語canonicalの一致を再確認した。10/8のT09も再照合済み。詳細は[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-09.json)に保存した。

[ART-2](https://app.plane.so/hiro-work/browse/ART-2/)をDoneにし、ART-1と運用Wikiへ根拠を反映した。10/8以降の本日までの対象2組に未完了はない。点検からの追加dispatch・再投稿は行っていない。日本語の残りは66本（Zenn9・Qiita57）。T44/T45は10/10・10/11の予定を維持し、先行公開しない。

### 2026-10-10の公開確認

T44「Idempotency Keyを付けるだけでは二重処理を防げない。結果の保存まで検証する」は、[Qiita](https://qiita.com/hiro123/items/b13669edaeffb9701f8e)で11:58:37 JSTに公開された。09:00目標から2時間58分37秒遅れた。[既存英語版](https://dev.to/hirodeath/an-idempotency-key-needs-stored-results-testing-retries-and-concurrent-requests-24bh)はID `4804226`、10/6 12:28:58 JSTの初回公開日時を維持し、10/10 11:58:38 JSTにcanonicalを上記Qiita URLへ更新した。英語の新規投稿ではない。

[公開run 38018903346](https://github.com/takahiro-saeki/articles/actions/runs/38018903346)と[再確認run 38028535933](https://github.com/takahiro-saeki/articles/actions/runs/38028535933)はいずれも成功。18:26 JSTの点検で、main `107dc06`の日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認した。認証なし実ページはHTTP 200、タイトル一致。T09・T40も再照合し、10/8以降の本日までの3組に未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-10.json)に根拠を保存した。

[ART-3](https://app.plane.so/hiro-work/browse/ART-3/)をDoneにし、ART-1と運用Wikiへ反映した。点検からの追加dispatch・再投稿は行っていない。日本語の残りは65本（Zenn9・Qiita56）。T45は10/11、次回Zennは10/17の予定を維持する。

### 2026-10-11の公開確認

T45「OutboxでDB更新と通知をつなぐ。通知の意図が残ることと重複しないことを分ける」は、[Qiita](https://qiita.com/hiro123/items/cd87126560ea16564d84)で11:28:27 JSTに公開された。09:00目標から2時間28分27秒遅れた。[既存英語版](https://dev.to/hirodeath/an-outbox-preserves-notification-intent-delivery-deduplication-is-a-separate-boundary-510h)はID `4809644`、10/7 10:39:03 JSTの初回公開日時を維持し、10/11 11:28:29 JSTにcanonicalを上記Qiita URLへ更新した。英語の新規投稿ではない。

[公開run 38105255072](https://github.com/takahiro-saeki/articles/actions/runs/38105255072)と[再確認run 38115488476](https://github.com/takahiro-saeki/articles/actions/runs/38115488476)はいずれも成功。18:35 JSTの点検で、main `53213d2`の日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認した。認証なし実ページはHTTP 200、タイトル一致。T09・T40・T44も再照合し、10/8以降、本日までの4組に未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-11.json)に根拠を保存した。

[ART-4](https://app.plane.so/hiro-work/browse/ART-4/)をDoneにし、ART-1と運用Wikiへ反映した。Zenn未公開4本のQiita回復と既存英語canonical更新はすべて完了。点検からの追加dispatch・再投稿は行っていない。日本語の残りは64本（Zenn9・Qiita55）。10/12から新しい日英1組の公開を予定し、次回Zennは10/17を維持する。全90組の公開は未完了のためART-1はIn Progressのままとする。

### 2026-10-12の公開確認

O13「マウス・タッチ・ゲームパッドの入力を、画面と一押しの単位で揃える」は、[Qiita](https://qiita.com/hiro123/items/863735a90e1085b3155d)で11:52:54 JSTに公開された。09:00目標から2時間52分54秒遅れた。[英語版](https://dev.to/hirodeath/define-one-input-action-per-screen-across-mouse-touch-and-gamepad-controls-2g4b)はID `4835448`、11:52:55 JSTに新規公開された。日本語の実公開後に公開し、canonicalは上記Qiita URLと一致する。

[公開run 38197525201](https://github.com/takahiro-saeki/articles/actions/runs/38197525201)と[再確認run 38209622051](https://github.com/takahiro-saeki/articles/actions/runs/38209622051)はいずれも成功。18:32 JSTの点検で、main `efccecc`の日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認した。認証なしの両実ページはHTTP 200、タイトル一致。10/8以降、本日までの5組すべてを再照合し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-12.json)に根拠を保存した。

[ART-5](https://app.plane.so/hiro-work/browse/ART-5/)をDoneにし、ART-1と運用Wikiへ反映した。点検からの追加dispatch・再投稿は行っていない。日本語の残りは63本（Zenn9・Qiita54）。次は10/13 O15、次回Zennは10/17。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-13の公開確認

O15「ゲームBGMの採用記録を、曲数・割当先・実ファイルで照合する」は、[Qiita](https://qiita.com/hiro123/items/2b9c97494a40746ce603)で13:08:12 JSTに公開された。09:00目標から4時間8分12秒遅れた。[英語版](https://dev.to/hirodeath/audit-a-game-soundtrack-by-selection-records-playback-slots-and-actual-files-4cai)はID `4841327`、13:08:13 JSTに新規公開された。日本語の実公開後に公開し、canonicalは上記Qiita URLと一致する。

[公開run 38344983145](https://github.com/takahiro-saeki/articles/actions/runs/38344983145)と[再確認run 38358301896](https://github.com/takahiro-saeki/articles/actions/runs/38358301896)はいずれも成功。18:36 JSTの点検で、main `a5043ab`の日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認した。認証なしの両実ページはHTTP 200、タイトル一致。10/8以降、本日までの6組すべてを再照合し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-13.json)に根拠を保存した。

[ART-6](https://app.plane.so/hiro-work/browse/ART-6/)をDoneにし、ART-1と運用Wikiへ反映した。点検からの追加dispatch・再投稿は行っていない。日本語の残りは62本（Zenn9・Qiita53）。次は10/14 O16、次回Zennは10/17。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-14の公開確認

O16「63秒から60秒へ。ゲームトレイラーの尺をコードと動画で照合する」は、[Qiita](https://qiita.com/hiro123/items/863a22e166413d0aae2e)で11:22:10 JSTに公開された。09:00目標から2時間22分10秒遅れた。[英語版](https://dev.to/hirodeath/from-63-seconds-to-60-checking-a-game-trailer-against-its-timeline-and-video-files-1b6h)はID `4847368`、11:22:13 JSTに新規公開された。日本語の実公開後に公開し、canonicalは上記Qiita URLと一致する。

[公開run 38500644364](https://github.com/takahiro-saeki/articles/actions/runs/38500644364)と[再確認run 38513168408](https://github.com/takahiro-saeki/articles/actions/runs/38513168408)はいずれも成功。18:26 JSTの点検で、main `3ffa209`の日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認した。認証なしの両実ページはHTTP 200、タイトル一致。10/8以降、本日までの7組すべてを再照合し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-14.json)に根拠を保存した。

[ART-7](https://app.plane.so/hiro-work/browse/ART-7/)をDoneにし、ART-1と運用Wikiへ反映した。点検からの追加dispatch・再投稿は行っていない。日本語の残りは61本（Zenn9・Qiita52）。次は10/15 O21、次回Zennは10/17。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-15の公開確認

O21「認証エラーのConfigurationを原因と決めつけず、復旧を確認する」は、[Qiita](https://qiita.com/hiro123/items/99a09ee6ee5cf25e8f94)で11:03:04 JSTに公開された。09:00目標から2時間3分4秒遅れた。[英語版](https://dev.to/hirodeath/verify-authentication-recovery-before-treating-configuration-as-the-root-cause-553m)はID `4853518`、11:03:05 JSTに新規公開された。日本語の実公開後に公開し、canonicalは上記Qiita URLと一致する。

[公開run 38668921281](https://github.com/takahiro-saeki/articles/actions/runs/38668921281)と[再確認run 38681793375](https://github.com/takahiro-saeki/articles/actions/runs/38681793375)はいずれも成功。18:34 JSTの点検で、main `227355c`の日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認した。認証なしの両実ページはHTTP 200、タイトル一致。10/8以降、本日までの8組すべてを再照合し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-15.json)に根拠を保存した。

[ART-8](https://app.plane.so/hiro-work/browse/ART-8/)をDoneにし、ART-1と運用Wikiへ反映した。点検からの追加dispatch・再投稿は行っていない。日本語の残りは60本（Zenn9・Qiita51）。次は10/16 P17、次回Zennは10/17。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-16の公開回復・確認

10:28 JST時点で本日分のrunは未開始、実行中runもなかった。保存済みIDがなく、Qiita・dev.toの公開一覧にも同一記事がないことを確認し、既存workflowを `date=2026-10-16`、`dry_run=false` で1回実行した。

P17「CodexチャットのTODOをPlaneへ集約するとき、同じテーマを重複扱いしない」は、[Qiita](https://qiita.com/hiro123/items/3a7028821f58605e86fe)で10:29:30 JSTに公開された。09:00目標から1時間29分30秒遅れた。[英語版](https://dev.to/hirodeath/consolidating-codex-todos-in-plane-without-merging-different-deliverables-18ca)はID `4859215`、10:29:31 JSTに新規公開された。日本語の実公開後に公開し、canonicalは上記Qiita URLと一致する。

[復旧run 38835383028](https://github.com/takahiro-saeki/articles/actions/runs/38835383028)は成功し、境界テスト12件も成功。ID・URL・verifiedをmain `96ef98a`へ保存した。10:30 JSTの点検で日英原稿と公開APIの本文・タイトル・著者、英語canonicalの一致を確認し、認証なしの両実ページはHTTP 200、タイトル一致。10/8以降、本日までの9組すべてを再照合し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-16.json)に根拠を保存した。

[ART-9](https://app.plane.so/hiro-work/browse/ART-9/)をDoneにし、ART-1と運用Wikiへ反映した。日本語の残りは59本（Zenn9・Qiita50）。次は10/17 O20、週1回のZenn初回。未来日の先行公開は行っていない。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-17の公開確認

週1回のZenn運用の初回O20「複数端末Pushの移行は、旧版のログアウトが残る間は終わらない」は、[Zenn](https://zenn.dev/hirodeath/articles/expo-multi-device-push-rollout)で10:47:59.955 JSTに公開された（ID `649873`）。09:00目標から1時間47分59.955秒遅れた。[英語版](https://dev.to/hirodeath/a-multi-device-push-rollout-remains-incomplete-while-old-logout-behavior-survives-3881)はID `4865168`、10:48:27.368 JSTに新規公開され、canonicalは上記Zenn URLと一致する。

[公開run 38992356619](https://github.com/takahiro-saeki/articles/actions/runs/38992356619)と[再確認run 39002039286](https://github.com/takahiro-saeki/articles/actions/runs/39002039286)はいずれも成功し、境界テスト12件も成功。20:08 JSTの点検で、main `71cbed8`とZennの認証なし実ページを照合し、HTTP 200・published・非プレビュー・タイトル・著者・path・公開日時・本文の表示テキスト・リンクの一致を確認した。

dev.to公開APIのローカル取得は404で、`X-Cache: HIT, HIT`、`Age: 36037`秒の応答だった。本人用APIでアカウント`hirodeath`と既存IDの`published:true`・本文Markdown・タイトル・著者・canonicalを確認した。認証なし実ページもHTTP 200で、全文の表示テキスト（コード表示ボタンと空白を除く）・canonical・公開日時が一致。両Actionsの公開API検証も成功しているため、公開済みと判定した。キャッシュされたAPI応答を理由に再投稿は行っていない。

10/8以降、本日までの10組・20実ページを確認し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-17.json)に根拠とAPIの例外を保存した。[ART-10](https://app.plane.so/hiro-work/browse/ART-10/)をDoneにし、ART-1・Project概要・運用Wikiへ反映した。追加dispatchはなし。日本語の残りは58本（Zenn8・Qiita50）。次は10/18 Qiita P19、次回Zennは10/24。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-18の公開確認

P19「一人開発のEstimateは、残り日数より抱えている作業の偏りに使う」は、[Qiita](https://qiita.com/hiro123/items/e7cf1e1dd800e839acc0)で10:45:41 JSTに公開された。09:00目標から1時間45分41秒遅れた。[英語版](https://dev.to/hirodeath/using-estimates-to-spot-overloaded-solo-projects-before-predicting-dates-3j62)はID `4869701`、10:45:42 JSTに新規公開され、canonicalは上記Qiita URLと一致する。

[公開run 39087639564](https://github.com/takahiro-saeki/articles/actions/runs/39087639564)と[再確認run 39096948528](https://github.com/takahiro-saeki/articles/actions/runs/39096948528)はいずれも成功し、境界テスト12件も成功。18:31 JSTの点検で、main `13a1759`の日英原稿と公開APIの本文・タイトル・著者を照合。認証なしの両実ページはHTTP 200、タイトル一致。日本語の実公開後に英語が公開されたことを確認した。

昨日O20のdev.to公開APIはキャッシュされた404（`X-Cache: HIT, HIT`、`Age: 116681`秒）が続くが、本人用APIでアカウント・既存ID・published:true・本文・タイトル・canonicalを照合し、認証なし実ページの全文とcanonicalも一致した。Zennの公開メタデータ・本文・リンクも再確認済み。本日P19の公開APIは正常で、昨日のAPI応答を根拠に再投稿はしていない。

10/8以降、本日までの11組・22実ページを確認し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-18.json)に根拠を保存した。[ART-11](https://app.plane.so/hiro-work/browse/ART-11/)をDoneにし、ART-1・運用Wikiへ反映した。追加dispatchはなし。日本語の残りは57本（Zenn8・Qiita49）。次は10/19 Qiita T14、次回Zennは10/24。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-19の公開確認

T14「useMemo・useCallbackで速くなる条件を、再計算の回数から確かめる」は、[Qiita](https://qiita.com/hiro123/items/2fda66bcf469a167e06b)で11:02:57 JSTに公開された。09:00目標から2時間2分57秒遅れた。[英語版](https://dev.to/hirodeath/when-usememo-and-usecallback-help-count-the-work-they-actually-skip-4hob)はID `4874778`、11:02:59 JSTに新規公開され、canonicalは上記Qiita URLと一致する。

[公開run 39188104155](https://github.com/takahiro-saeki/articles/actions/runs/39188104155)と[再確認run 39200001571](https://github.com/takahiro-saeki/articles/actions/runs/39200001571)はいずれも成功し、境界テスト12件も成功。18:36 JSTの点検で、main `170bb94`の日英原稿と公開APIの本文・タイトル・著者を照合。認証なしの両実ページはHTTP 200、タイトル一致。日本語の実公開後に英語が公開されたことを確認した。

10/17 O20のdev.to公開APIは今回HTTP 200となり、本文・タイトル・著者・既存ID・canonicalが一致した。前回までのキャッシュされた404は今回観測されていない。Zennの公開メタデータ・本文・リンクも再確認し、過去11組の保存済みIDと初回公開日時は維持されている。

10/8以降、本日までの12組・24実ページを確認し、未完了なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-19.json)に根拠を保存した。[ART-12](https://app.plane.so/hiro-work/browse/ART-12/)をDoneにし、ART-1・運用Wikiへ反映した。追加dispatchはなし。日本語の残りは56本（Zenn8・Qiita48）。次は10/20 Qiita T18、次回Zennは10/24。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-20の公開確認

T18「Suspenseの境界を狭めると何が残るか。初回表示と再取得を5条件で比べる」は、[Qiita](https://qiita.com/hiro123/items/d0ed79eedc219863500c)で11:19:48 JSTに公開された。09:00目標から2時間19分48秒遅れた。[英語版](https://dev.to/hirodeath/what-stays-visible-when-a-suspense-boundary-moves-five-loading-cases-3fnp)はID `4880744`、11:19:49 JSTに新規公開され、canonicalは上記Qiita URLと一致する。

[公開run 39358302822](https://github.com/takahiro-saeki/articles/actions/runs/39358302822)と[再確認run 39370946168](https://github.com/takahiro-saeki/articles/actions/runs/39370946168)はいずれも成功し、境界テスト12件も成功。18:27 JSTの点検で、main `68dcb8e`の日英原稿と公開APIの本文・タイトル・著者を照合。認証なしの両実ページはHTTP 200、タイトル一致。日本語の実公開後に英語が公開されたことを確認した。

10/8以降、本日までの13組・26実ページを確認。Qiita12本と英語13本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn O20も公開メタデータ・本文・リンクを再確認した。過去12組の保存済みIDと初回公開日時は維持されている。

[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-20.json)に根拠を保存した。[ART-13](https://app.plane.so/hiro-work/browse/ART-13/)をDoneにし、ART-1・運用Wikiへ反映した。10/8以降、本日までの未完了なし。追加dispatchはなし。日本語の残りは55本（Zenn8・Qiita47）。次は10/21 Qiita O25、次回Zennは10/24。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-21の公開確認

O25「VOLT NOMADのLT資料を5分へ絞る。制作工程より、残す判断を先に決める」は、[Qiita](https://qiita.com/hiro123/items/5b9ce0d04a59f38f5efa)で11:12:52 JSTに公開された。09:00目標から2時間12分52秒遅れた。[英語版](https://dev.to/hirodeath/editing-a-volt-nomad-talk-to-five-minutes-allocate-time-to-decisions-4dn8)はID `4886381`、11:12:54 JSTに新規公開され、canonicalは上記Qiita URLと一致する。

[公開run 39531743948](https://github.com/takahiro-saeki/articles/actions/runs/39531743948)と[再確認run 39545082162](https://github.com/takahiro-saeki/articles/actions/runs/39545082162)はいずれも成功し、境界テスト12件も成功。18:31 JSTの点検で、main `58ed4c8`の日英原稿と公開APIの本文・タイトル・著者を照合。認証なしの両実ページはHTTP 200、タイトル一致。日本語の実公開後に英語が公開されたことを確認した。

10/8以降、本日までの14組・28実ページを確認。Qiita13本と英語14本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn O20も公開メタデータ・本文・リンクを再確認した。過去13組の保存済みIDと初回公開日時は維持されている。

[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-21.json)に根拠を保存した。[ART-14](https://app.plane.so/hiro-work/browse/ART-14/)をDoneにし、ART-1・運用Wikiへ反映した。10/8以降、本日までの未完了なし。追加dispatchはなし。日本語の残りは54本（Zenn8・Qiita46）。次は10/22 Qiita T02、次回Zennは10/24。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-22の公開確認

T02「TypeScriptのsatisfies・型注釈・asを、推論結果と欠落チェックで比べる」は、[Qiita](https://qiita.com/hiro123/items/df2b5c521387bc991b49)で11:07:13 JSTに公開された。09:00目標から2時間7分13秒遅れた。[英語版](https://dev.to/hirodeath/comparing-satisfies-type-annotations-and-assertions-through-compiler-output-4f50)はID `4892731`、11:07:14 JSTに新規公開され、canonicalは上記Qiita URLと一致する。

[公開run 39709589090](https://github.com/takahiro-saeki/articles/actions/runs/39709589090)と[再確認run 39723257006](https://github.com/takahiro-saeki/articles/actions/runs/39723257006)はいずれも成功し、境界テスト12件も成功。18:26 JSTの点検で、main `e513068`の日英原稿と公開APIの本文・タイトル・著者を照合。認証なしの両実ページはHTTP 200、タイトル一致。日本語の実公開後に英語が公開されたことを確認した。

10/8以降、本日までの15組・30実ページを確認。Qiita14本と英語15本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn O20も公開メタデータ・本文・リンクを再確認した。過去14組の保存済みIDと初回公開日時は維持されている。

[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-22.json)に根拠を保存した。[ART-15](https://app.plane.so/hiro-work/browse/ART-15/)をDoneにし、ART-1・運用Wikiへ反映した。10/8以降、本日までの未完了なし。追加dispatchはなし。日本語の残りは53本（Zenn8・Qiita45）。次は10/23 Qiita T04、次回Zennは10/24。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-23の公開確認

T04「typeとinterfaceは、宣言の追加と競合時のエラーで使い分ける」は、[Qiita](https://qiita.com/hiro123/items/816c214eb80036fbe359)で11:12:33 JSTに公開された。09:00目標から2時間12分33秒遅れた。[英語版](https://dev.to/hirodeath/choosing-type-or-interface-by-declaration-merging-and-conflict-diagnostics-2ob8)はID `4902233`、11:12:35 JSTに新規公開され、canonicalは上記Qiita URLと一致する。

[公開run 39888293383](https://github.com/takahiro-saeki/articles/actions/runs/39888293383)と[再確認run 39901626871](https://github.com/takahiro-saeki/articles/actions/runs/39901626871)はいずれも成功し、境界テスト12件も成功。18:31 JSTの点検で、main `54440c5`の日英原稿と公開APIの本文・タイトル・著者を照合。認証なしの両実ページはHTTP 200、タイトル一致。日本語の実公開後に英語が公開されたことを確認した。

10/8以降、本日までの16組・32実ページを確認。Qiita15本と英語16本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn O20も公開メタデータ・本文・リンクを再確認した。過去15組の保存済みIDと初回公開日時は維持されている。

[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-23.json)に根拠を保存した。[ART-16](https://app.plane.so/hiro-work/browse/ART-16/)をDoneにし、ART-1・運用Wikiへ反映した。10/8以降、本日までの未完了なし。追加dispatchはなし。日本語の残りは52本（Zenn8・Qiita44）。次は10/24（土）Zenn O22。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-24の公開確認

O22「ゲスト回答をアカウントへ引き継ぐ。名前ではなく回答の操作権を渡す」は、[Zenn](https://zenn.dev/hirodeath/articles/guest-identity-without-placeholder-user)で11:11:03.272 JSTに公開された（ID `649880`）。09:00目標から2時間11分3.272秒遅れた。[英語版](https://dev.to/hirodeath/claim-guest-responses-by-transferring-control-of-a-record-not-matching-a-name-k1e)はID `4908268`、11:11:29 JSTに公開された。日本語の実公開後に公開され、canonicalは上記Zenn URLと一致する。

[公開run 40053087392](https://github.com/takahiro-saeki/articles/actions/runs/40053087392)と[再確認run 40062526689](https://github.com/takahiro-saeki/articles/actions/runs/40062526689)はいずれも成功し、境界テスト12件と公開API検証も成功。18:28 JSTの点検ではmain `5fe34c9`を基準に10/8〜10/24の17組・34実ページを再確認した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita15本・英語17本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文の表示テキスト・リンクが一致した。過去16組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-24.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り51組（日本語Zenn7・Qiita44と英語51）。次は10/25 Qiita T05、次回Zennは10/31。全90組の公開は未完了のためART-1はIn Progressを維持する。Plane MCPの接続問題は既報のまま継続している。ブラウザでhiro-workを確認してART-17をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。再読み込み後の本文と状態を確認済み。

### 2026-10-25の公開確認

T05「enumをliteral unionへ変える前に、生成されるJavaScriptを確認する」は、[Qiita](https://qiita.com/hiro123/items/dd7c31db2fa5a551396c)で10:57:21 JSTに公開された（ID `dd7c31db2fa5a551396c`）。09:00目標から1時間57分21秒遅れた。[英語版](https://dev.to/hirodeath/inspect-emitted-javascript-before-replacing-enums-with-literal-unions-12f6)はID `4912979`、10:57:23 JSTに公開され、canonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 40152596657](https://github.com/takahiro-saeki/articles/actions/runs/40152596657)と[再確認run 40162339795](https://github.com/takahiro-saeki/articles/actions/runs/40162339795)はいずれも成功し、境界テスト12件と公開API検証も成功。18:27 JSTの点検ではmain `9cf0ef4`を基準に10/8〜10/25の18組・36実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita16本・英語18本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去17組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-25.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り50組（日本語Zenn7・Qiita43と英語50）。次は10/26 Qiita T06、次回Zennは10/31、最終予定は12/14。Plane MCPの接続問題は既報のまま継続している。ブラウザでhiro-workを確認し、ART-18をDoneへ更新、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。再読み込み後の保存内容を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-26の公開確認

T06「import typeを省くと何が残るか。tscとesbuildで副作用まで比較する」は、[Qiita](https://qiita.com/hiro123/items/943c447584e4a7f4c3ae)で10:58:58 JSTに公開された（ID `943c447584e4a7f4c3ae`）。09:00目標から1時間58分58秒遅れた。[英語版](https://dev.to/hirodeath/what-remains-without-import-type-comparing-tsc-esbuild-and-side-effects-3pmi)はID `4918311`、10:58:59 JSTに公開され、canonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 40256821074](https://github.com/takahiro-saeki/articles/actions/runs/40256821074)と[再確認run 40270129729](https://github.com/takahiro-saeki/articles/actions/runs/40270129729)はいずれも成功し、境界テスト12件と公開API検証も成功。18:33 JSTの点検ではmain `4382748`を基準に10/8〜10/26の19組・38実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita17本・英語19本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去18組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-26.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り49組（日本語Zenn7・Qiita42と英語49）。次は10/27 Qiita T07、次回Zennは10/31、最終予定は12/14。Plane MCPの接続問題は既報のまま継続している。ブラウザでhiro-workを確認し、ART-19をDoneへ更新、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。再読み込み後の保存内容を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-27の公開確認

T07「structuredCloneとJSON往復コピーを、値と参照の壊れ方で比べる」は、[Qiita](https://qiita.com/hiro123/items/c571f84cad78f7f1919a)で11:36:55 JSTに公開された（ID `c571f84cad78f7f1919a`）。09:00目標から2時間36分55秒遅れた。[英語版](https://dev.to/hirodeath/comparing-structuredclone-and-json-copies-through-values-and-reference-identity-2noe)はID `4925161`、11:36:56 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 40439441406](https://github.com/takahiro-saeki/articles/actions/runs/40439441406)と[再確認run 40452497788](https://github.com/takahiro-saeki/articles/actions/runs/40452497788)はいずれも成功し、境界テスト12件と公開API検証も成功。18:28 JSTの点検ではmain `4f2f75f`を基準に10/8〜10/27の20組・40実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita18本・英語20本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去19組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-27.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り48組（日本語Zenn7・Qiita41と英語48）。次は10/28 Qiita T08、次回Zennは10/31、最終予定は12/14。Plane MCPがOAuth接続で利用可能になり、各書き込み前にhiro-workを確認して[ART-20](https://app.plane.so/hiro-work/browse/ART-20/)をDoneへ更新、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認し、10/23から継続していたMCP接続問題の復旧を確認した。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-28の公開確認

T08「AbortControllerでタイマーを止める。開始前・待機中・完了後の7条件を確認する」は、[Qiita](https://qiita.com/hiro123/items/fad56597209be02192ae)で11:45:40 JSTに公開された（ID `fad56597209be02192ae`）。09:00目標から2時間45分40秒遅れた。[英語版](https://dev.to/hirodeath/cancelling-timers-with-abortcontroller-seven-cases-including-cleanup-1g7c)はID `4931669`、11:45:42 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 40622805866](https://github.com/takahiro-saeki/articles/actions/runs/40622805866)と[再確認run 40638504889](https://github.com/takahiro-saeki/articles/actions/runs/40638504889)はいずれも成功し、境界テスト12件と公開API検証も成功。18:34 JSTの点検ではmain `e3c48f1`を基準に10/8〜10/28の21組・42実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita19本・英語21本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去20組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-28.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り47組（日本語Zenn7・Qiita40と英語47）。次は10/29 Qiita T11、次回Zennは10/31、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-21](https://app.plane.so/hiro-work/browse/ART-21/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-29の公開確認

T11「Reactのkeyをindexにすると入力欄はどうずれるか。値の持ち主を分けて再現する」は、[Qiita](https://qiita.com/hiro123/items/0b0e7465b39bcb4cf573)で12:06:22 JSTに公開された（ID `0b0e7465b39bcb4cf573`）。09:00目標から3時間6分22秒遅れた。[英語版](https://dev.to/hirodeath/how-index-keys-affect-inputs-compare-dom-row-state-and-parent-state-bgn)はID `4937976`、12:06:24 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 40810215020](https://github.com/takahiro-saeki/articles/actions/runs/40810215020)と[再確認run 40824679877](https://github.com/takahiro-saeki/articles/actions/runs/40824679877)はいずれも成功し、境界テスト12件と公開API検証も成功。18:30 JSTの点検ではmain `564cca6`を基準に10/8〜10/29の22組・44実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita20本・英語22本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。全22組の保存済みIDと初回公開日時を13:22の点検結果から維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-29.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り46組（日本語Zenn7・Qiita39と英語46）。次は10/30 Qiita T12、次回Zennは10/31 P08、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-22](https://app.plane.so/hiro-work/browse/ART-22/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-30の公開確認

T12「Strict ModeでEffectが二度動く条件を、購読のsetupとcleanupで確認する」は、[Qiita](https://qiita.com/hiro123/items/02b3684dd1cd4dec3db6)で12:10:30 JSTに公開された（ID `02b3684dd1cd4dec3db6`）。09:00目標から3時間10分30秒遅れた。[英語版](https://dev.to/hirodeath/when-strict-mode-reruns-effects-inspect-subscription-setup-and-cleanup-1b0c)はID `4944457`、12:10:31 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 40995863661](https://github.com/takahiro-saeki/articles/actions/runs/40995863661)と[再確認run 41009605296](https://github.com/takahiro-saeki/articles/actions/runs/41009605296)はいずれも成功し、境界テスト12件と公開API検証も成功。21:07 JSTの点検ではmain `ab01972`を基準に10/8〜10/30の23組・46実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita21本・英語23本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn2本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去22組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-30.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り45組（日本語Zenn7・Qiita38と英語45）。次は10/31（土）Zenn P08、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-23](https://app.plane.so/hiro-work/browse/ART-23/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-10-31の公開確認

P08「週末に終わらなかった作業を、CycleとリリースModuleでどう扱うか」は、[Zenn](https://zenn.dev/hirodeath/articles/plane-cycle-release-module)で11:55:58.043 JSTに公開された（ID `649890`）。09:00目標から2時間55分58.043秒遅れた。[英語版](https://dev.to/hirodeath/carrying-unfinished-work-between-plane-cycles-without-closing-the-release-4lf8)はID `4950455`、11:56:25 JSTに公開され、公開APIとHTMLのcanonicalは上記Zenn URLと一致する。土曜1本の予定どおりに日本語が公開され、その実公開後に英語が公開されたことを確認した。

[公開run 41162135965](https://github.com/takahiro-saeki/articles/actions/runs/41162135965)と[再確認run 41172802461](https://github.com/takahiro-saeki/articles/actions/runs/41172802461)はいずれも成功し、境界テスト12件と公開API検証も成功。18:27 JSTの点検ではmain `65091ad`を基準に10/8〜10/31の24組・48実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita21本・英語24本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去23組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-10-31.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り44組（日本語Zenn6・Qiita38と英語44）。次は11/1 Qiita T13、次回Zennは11/7、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-24](https://app.plane.so/hiro-work/browse/ART-24/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。Projectの概要に残っていた古い次回Zenn予定も11/7へ更新した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-01の公開確認

T13「controlled inputの再実行はstateの置き場所で変わる。10・100・500項目で比較する」は、[Qiita](https://qiita.com/hiro123/items/78cb5e40cc145c2ff5d8)で11:49:40 JSTに公開された（ID `78cb5e40cc145c2ff5d8`）。09:00目標から2時間49分40秒遅れた。[英語版](https://dev.to/hirodeath/controlled-input-work-depends-on-state-placement-compare-10-100-and-500-fields-3kfh)はID `4955566`、11:49:41 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 41266741744](https://github.com/takahiro-saeki/articles/actions/runs/41266741744)と[再確認run 41278760948](https://github.com/takahiro-saeki/articles/actions/runs/41278760948)はいずれも成功し、境界テスト12件と公開API検証も成功。18:32 JSTの点検ではmain `885ecda`を基準に10/8〜11/1の25組・50実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita22本・英語25本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去24組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-01.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り43組（日本語Zenn6・Qiita37と英語43）。次は11/2 Qiita T15、次回Zennは11/7、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-25](https://app.plane.so/hiro-work/browse/ART-25/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-02の公開確認

T15「useSyncExternalStoreで通知だけでは更新されない理由と、SSRの初期snapshotを確認する」は、[Qiita](https://qiita.com/hiro123/items/f25c5fe8d0bb1402cb40)で11:56:52 JSTに公開された（ID `f25c5fe8d0bb1402cb40`）。09:00目標から2時間56分52秒遅れた。[英語版](https://dev.to/hirodeath/usesyncexternalstore-test-snapshot-identity-and-the-initial-ssr-value-4240)はID `4959951`、11:56:56 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 41380379767](https://github.com/takahiro-saeki/articles/actions/runs/41380379767)と[再確認run 41396745768](https://github.com/takahiro-saeki/articles/actions/runs/41396745768)はいずれも成功し、境界テスト12件と公開API検証も成功。18:29 JSTの点検ではmain `ffeca02`を基準に10/8〜11/2の26組・52実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita23本・英語26本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去25組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-02.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り42組（日本語Zenn6・Qiita36と英語42）。次は11/3 Qiita T16、次回Zennは11/7、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-26](https://app.plane.so/hiro-work/browse/ART-26/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-03の公開確認

T16「Reactのcallback refが返すcleanupを、同じDOMの再描画と型検査で確かめる」は、[Qiita](https://qiita.com/hiro123/items/d36e10885b95a6dfee92)で13:14:59 JSTに公開された（ID `d36e10885b95a6dfee92`）。09:00目標から4時間14分59秒遅れた。[英語版](https://dev.to/hirodeath/testing-callback-ref-cleanup-on-the-same-dom-node-and-in-typescript-5e3e)はID `4966454`、13:15:00 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 41576984872](https://github.com/takahiro-saeki/articles/actions/runs/41576984872)と[再確認run 41591328339](https://github.com/takahiro-saeki/articles/actions/runs/41591328339)はいずれも成功し、境界テスト12件と公開API検証も成功。18:35 JSTの点検ではmain `718b465`を基準に10/8〜11/3の27組・54実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita24本・英語27本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去26組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-03.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り41組（日本語Zenn6・Qiita35と英語41）。次は11/4 Qiita T17、次回Zennは11/7、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-27](https://app.plane.so/hiro-work/browse/ART-27/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-04の公開確認

T17「useActionStateは入力値も残してくれるか。通常のフォームstateと9条件で比較する」は、[Qiita](https://qiita.com/hiro123/items/ffbb8428c1da5dc00651)で12:34:01 JSTに公開された（ID `ffbb8428c1da5dc00651`）。09:00目標から3時間34分01秒遅れた。[英語版](https://dev.to/hirodeath/does-useactionstate-preserve-input-nine-comparisons-with-manual-form-state-32m7)はID `4972846`、12:34:03 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 41767891015](https://github.com/takahiro-saeki/articles/actions/runs/41767891015)と[再確認run 41783454948](https://github.com/takahiro-saeki/articles/actions/runs/41783454948)はいずれも成功し、境界テスト12件と公開API検証も成功。18:35 JSTの点検ではmain `0fdb816`を基準に10/8〜11/4の28組・56実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita25本・英語28本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去27組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-04.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り40組（日本語Zenn6・Qiita34と英語40）。次は11/5 Qiita T10、次回Zennは11/7、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-28](https://app.plane.so/hiro-work/browse/ART-28/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-05の公開確認

T10「JavaScriptのusingは、returnや例外の後で何を解放するか。9条件で確認する」は、[Qiita](https://qiita.com/hiro123/items/273e780a083803e5db4e)で12:54:26 JSTに公開された（ID `273e780a083803e5db4e`）。09:00目標から3時間54分26秒遅れた。[英語版](https://dev.to/hirodeath/what-javascript-using-disposes-after-returns-and-exceptions-nine-checks-570f)はID `4979127`、12:54:28 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 41964461349](https://github.com/takahiro-saeki/articles/actions/runs/41964461349)と[再確認run 41981507791](https://github.com/takahiro-saeki/articles/actions/runs/41981507791)はいずれも成功し、境界テスト12件と公開API検証も成功。18:35 JSTの点検ではmain `b5dc6cf`を基準に10/8〜11/5の29組・58実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita26本・英語29本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去28組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-05.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り39組（日本語Zenn6・Qiita33と英語39）。次は11/6 Qiita T22、次回Zennは11/7、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-29](https://app.plane.so/hiro-work/browse/ART-29/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-06の公開確認

T22「Next.jsのMiddlewareをProxyへ移す。名前の変換後にmatcherとruntimeを確認する」は、[Qiita](https://qiita.com/hiro123/items/4d55773b8550233efb42)で12:52:34 JSTに公開された（ID `4d55773b8550233efb42`）。09:00目標から3時間52分34秒遅れた。[英語版](https://dev.to/hirodeath/migrating-nextjs-middleware-to-proxy-verify-the-matcher-and-runtime-after-renaming-1o58)はID `4985706`、12:52:35 JSTに公開され、公開APIとHTMLのcanonicalは上記Qiita URLと一致する。日本語の実公開後に英語が公開されたことを確認した。

[公開run 42159130434](https://github.com/takahiro-saeki/articles/actions/runs/42159130434)と[再確認run 42175043533](https://github.com/takahiro-saeki/articles/actions/runs/42175043533)はいずれも成功し、境界テスト12件と公開API検証も成功。18:42 JSTの点検ではmain `f0b1cd5`を基準に10/8〜11/6の30組・60実ページを再照合した。認証なし実ページは全てHTTP 200・タイトル一致。Qiita27本・英語30本の公開APIで本文・タイトル・著者・canonicalが一致し、Zenn3本はpublished・非プレビュー・公開メタデータ・本文表示テキスト・リンクが一致した。過去29組の保存済みIDと初回公開日時を維持し、未完了・期限超過なし。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-06.json)に根拠を保存した。

追加dispatch・再投稿は行っていない。残り38組（日本語Zenn6・Qiita32と英語38）。次は11/7（土）Zenn P10、最終予定は12/14。各書き込み前にPlaneのhiro-workを確認して[ART-30](https://app.plane.so/hiro-work/browse/ART-30/)をDoneへ更新し、ART-1と運用Wikiへ根拠・残数・次回予定を反映した。APIによる読み戻しで本文・リンク・状態と既存履歴の保持を確認済み。全90組の公開は未完了のためART-1はIn Progressを維持する。

### 2026-11-07の公開確認

P10「個人開発のInitiativeは、全プロダクトを入れる前に共通の完了条件を決める」の日本語版は12:27:29.787 JSTに公開された（Zenn ID 649893）。09:00の目標から3時間27分29.787秒遅れた。英語版は12:27:57 JSTに公開され（dev.to ID 4991673）、公開APIとHTMLのcanonicalはいずれも日本語版のURLと一致した。[Zenn](https://zenn.dev/hirodeath/articles/plane-initiative-personal-products)／[dev.to](https://dev.to/hirodeath/define-shared-acceptance-criteria-before-adding-every-personal-product-to-a-plane-initiative-9kn)

公開runと再確認runはそれぞれ12件のテストに合格し、同じ日英URLを検証した。18:34 JSTにmain `e6c859e` と10/8〜11/7の31組を照合し、認証なしで62ページすべてがHTTP 200を返し、タイトルが一致することを確認した。Zenn 4本は公開状態・表示本文・リンク、Qiita 27本とdev.to 31本はAPIの本文・著者・IDを照合した。英語版31本のcanonicalと、過去30組のID・初回公開日時も一致した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/42334082431)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/42344466243)／[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-07.json)

制作進捗表で公開確認済みは53/90組。残り37組の日本語版はZenn 5本、Qiita 32本。次は11/8のQiita（T23）、次のZennは11/14、最終予定は12/14。ART-31をDoneにし、ART-1はIn Progressを維持した。[ART-31](https://app.plane.so/hiro-work/browse/ART-31/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-08の公開確認

T23「Next.jsのEdgeとNode.jsを同じ処理で比べる。build成功と実行成功は分けて確認する」は、Qiitaで11:55:15 JSTに公開された（ID `bbae53f94798eacb90ad`）。09:00の目標から2時間55分15秒遅れた。dev.toはその1秒後の11:55:16 JSTに公開された（ID `4996644`）。英語版の公開APIとHTMLのcanonicalはいずれも日本語版のURLと一致した。[Qiita](https://qiita.com/hiro123/items/bbae53f94798eacb90ad)／[dev.to](https://dev.to/hirodeath/comparing-nextjs-edge-and-nodejs-a-successful-build-is-not-a-successful-request-4cf3)

18:36 JSTにmain `907401b` と10/8〜11/8の32組を照合した。日英64ページすべてが認証なしでHTTP 200を返した。Qiita 28本とdev.to 32本の著者・タイトル・本文、Zenn 4本の公開状態・表示本文・リンク、英語版32本のcanonicalを確認した。既刊31組のID・初回公開日時は前日の記録と一致した。公開・再確認の両runでテスト12件と公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/42440517974)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/42452598313)／[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-08.json)

制作進捗表では54/90組が公開確認済み。残り36組の日本語版はZenn 5本、Qiita 31本。次は11/9のQiita（T24）、次のZennは11/14、最終予定は12/14。ART-32はDone、ART-1はIn Progress。[ART-32](https://app.plane.so/hiro-work/browse/ART-32/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-09の公開確認

T24「NEXT_PUBLICは起動時に変わるか。同じNext.js buildを別の環境変数で動かして確認する」は、Qiitaで12:16:08 JSTに公開された（ID `a8a76cf36108e1acd369`）。09:00の目標から3時間16分8秒遅れた。dev.toはその1秒後の12:16:09 JSTに公開された（ID `5001555`）。英語版の公開APIとHTMLのcanonicalはいずれも日本語版のURLと一致した。[Qiita](https://qiita.com/hiro123/items/a8a76cf36108e1acd369)／[dev.to](https://dev.to/hirodeath/do-nextpublic-values-change-at-startup-run-one-nextjs-build-with-two-environments-1i1b)

18:34 JSTにmain `6103861` と10/8〜11/9の33組を照合した。認証なしで日英66ページを閲覧し、Qiita 29本とdev.to 33本の著者・タイトル・本文、Zenn 4本の公開状態・表示本文・リンクを確認した。英語版33本のcanonicalと、既刊32組のID・初回公開日時も記録と一致した。公開と再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/42555439202)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/42571734678)／[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-09.json)

制作進捗表では55/90組が公開確認済み。残り35組の日本語版はZenn 5本、Qiita 30本。次は11/10のQiita（T25）、次のZennは11/14、最終予定は12/14。ART-33はDone、ART-1はIn Progress。[ART-33](https://app.plane.so/hiro-work/browse/ART-33/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-10の公開確認

T25「Next.jsのImageはどの画像を取得するか。src・srcset・currentSrcを実ブラウザーで比べる」は、[Qiita](https://qiita.com/hiro123/items/ea4b4088ece2f4135edf)で13:55:16 JSTに公開された（ID `ea4b4088ece2f4135edf`）。09:00の目標から4時間55分16秒遅れた。[dev.to](https://dev.to/hirodeath/which-image-does-nextjs-image-fetch-compare-src-srcset-and-currentsrc-in-a-browser-44b9)は2秒後の13:55:18 JSTに公開された（ID `5008542`）。英語版のAPIとHTMLのcanonicalはどちらも日本語版の公開URLを指している。

18:33 JSTにmain `3c727fe` と10/8〜11/10の34組を照合した。日英68ページを認証なしで閲覧し、Qiita 30本とdev.to 34本はAPIの著者・タイトル・本文、Zenn 4本は公開状態・表示本文・リンクを確認した。英語版34本のcanonicalと、既刊33組のID・初回公開日時も記録と一致した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/42758840827)と[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/42773313160)はともにテスト12件と公開確認に成功し、手動再実行は不要だった。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-10.json)

制作進捗表では56/90組が公開確認済み。残り34組の日本語版はZenn 5本、Qiita 29本。次は11/11のQiita（T38）、次のZennは11/14、最終予定は12/14。[ART-34](https://app.plane.so/hiro-work/browse/ART-34/)はDone、[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)はIn Progress。

### 2026-11-11の公開確認

T38「SQLiteの外部キーだけでは子のindexはできない。親削除の検索計画で確認する」は、[Qiita](https://qiita.com/hiro123/items/ccf00a4a7f6b62166ac1)で12:24:27 JSTに公開された（ID `ccf00a4a7f6b62166ac1`）。09:00の目標から3時間24分27秒遅れた。[dev.to](https://dev.to/hirodeath/sqlite-foreign-keys-do-not-create-child-indexes-inspect-a-parent-deletion-plan-1lm7)の公開は12:24:28 JSTで、日本語版の1秒後だった（ID `5014093`）。英語版のAPIとHTMLのcanonicalはどちらも日本語版の公開URLを指している。

18:35 JSTにmain `6ca3db0` と10/8〜11/11の35組を照合した。日英70ページを認証なしで閲覧し、Qiita 31本とdev.to 35本の著者・タイトル・本文、Zenn 4本の公開状態・表示本文・リンクを確認した。英語版35本のcanonicalは各日本語版を指し、既刊34組のID・初回公開日時は前日の記録と一致した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/42952531757)と[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/42969802406)はともにテスト12件と公開確認に成功した。[35組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-11.json)

制作進捗表では57/90組が公開確認済み。残り33組の日本語版はZenn 5本、Qiita 28本。次は11/12のQiita（P05）、次のZennは11/14、最終予定は12/14。[ART-35](https://app.plane.so/hiro-work/browse/ART-35/)はDone、[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)はIn Progress。

### 2026-11-12の公開確認

P05「Planeのラベルを足す前に、状態と優先度で探せる作業を数える」は、Qiitaで13:34:16 JSTに公開された（ID `f1bbbf026689df5c5977`）。09:00の目標から4時間34分16秒遅れた。dev.toは1秒後の13:34:17 JSTに公開され（ID `5020652`）、APIとHTMLのcanonicalは日本語版の公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/f1bbbf026689df5c5977)／[dev.to](https://dev.to/hirodeath/before-adding-plane-labels-count-what-states-and-priorities-already-tell-you-2l61)

19:03 JSTにmain `9a20912` と10/8以降の36組を照合した。日英72ページをログインなしで閲覧し、Qiita 32本・dev.to 36本は著者・タイトル・本文、Zenn 4本は公開状態・表示本文・リンクを確認した。英語版36本のcanonicalと既刊35組のID・初回公開日時も一致した。個人GitHub認証が確認でき、公開・再確認の両runでテスト12件と公開検証が成功したことを確認した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/43155654217)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/43172467668)／[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-12.json)

制作進捗表では58/90組が公開確認済み。残り32組の日本語版はQiita 27本、Zenn 5本。次は11/13のQiita（P06）、次のZennは11/14、最終予定は12/14。ART-36はDone、ART-1はIn Progress。運用Wikiが更新サイズの上限に達したため、10/10〜10/31の記録を子ページに移し、本文とリンクの一致を確認した。[ART-36](https://app.plane.so/hiro-work/browse/ART-36/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)／[10月の点検記録](plane-summary-2026-10-10-31.html)

### 2026-11-13の公開確認

P06「Planeの横断Viewが0件でも、今日の作業がないとは限らない」は、Qiitaで12:48:20 JSTに公開された（ID `cada1ba1820049fe28f5`）。09:00の目標から3時間48分20秒遅れた。英語版は12:48:21 JSTに公開され（dev.to ID `5026899`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLを指している。[Qiita](https://qiita.com/hiro123/items/cada1ba1820049fe28f5)／[dev.to](https://dev.to/hirodeath/an-empty-cross-project-plane-view-does-not-mean-there-is-no-work-for-today-1eba)

18:28 JSTにmain `9cf8d99` と10/8以降の37組を照合した。日英74ページを認証なしで閲覧し、Qiita 33本・dev.to 37本はAPIの著者・タイトル・本文、Zenn 4本は公開状態・表示本文・リンクを確認した。すべての英語版でcanonicalが各日本語版と一致し、既刊36組のIDと初回公開日時も前日の記録と一致した。公開と再確認の両runでテスト12件と公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/43361355746)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/43379438046)／[点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-13.json)

制作進捗表では59/90組が公開確認済み。残り31組の日本語版はQiita 26本、Zenn 5本。次は11/14（土）のZenn（O19）、最終予定は12/14。ART-37はDone、ART-1はIn Progress。[ART-37](https://app.plane.so/hiro-work/browse/ART-37/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-14の公開確認（11/15 08:32 JST点検）

O19「2サービスの保守を、Web・OTA・ネイティブの配布経路で棚卸しする」は11/14（土）12:46:15.949 JSTにZennで公開された（ID `649903`、09:00の目標から3時間46分15.949秒遅れ）。英語版は12:46:43 JSTに公開され（dev.to ID `5033266`）、APIと公開ページのcanonicalはどちらもZennの公開URLと一致した。[Zenn](https://zenn.dev/hirodeath/articles/solo-web-ios-maintenance-scope)／[dev.to](https://dev.to/hirodeath/auditing-maintenance-across-two-apps-by-web-ota-and-native-release-paths-2kd5)

公開runはZennの初回取得で403を受け、同じrun内の再確認で公開を確認した。公開・再確認の両runでテスト12件が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/43553306858)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/43565057598)

11/15 08:32 JSTにmain `3ffb677` を基準に、10/8〜11/14の38組・76ページをログインなしで照合した。日本語はQiita 33本とZenn 5本。英語版38本のcanonical、既刊37組のIDと初回公開日時はいずれも記録と一致した。[38組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-14.json)

制作進捗表は60/90組が公開確認済み。残り30組（Qiita 26本、Zenn 4本）は11/15のQiita（P07、09:00 JST目標）から12/14まで。次のZennは11/21。ART-38はDone、ART-1はIn Progress。[ART-38](https://app.plane.so/hiro-work/browse/ART-38/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-15の公開確認

P07「PlaneのPQLは括弧で結果が変わる。121件と150件を状態別に照合する」は12:25:40 JSTにQiitaで公開された（ID `8c2b1d1851c405782dd6`）。09:00の目標から3時間25分40秒遅れた。dev.toの公開は1秒後の12:25:41 JST（ID `5039148`）。英語版のAPIとHTMLのcanonicalはいずれもQiitaの公開URLを指している。[Qiita](https://qiita.com/hiro123/items/8c2b1d1851c405782dd6)／[dev.to](https://dev.to/hirodeath/parentheses-change-plane-pql-results-compare-121-and-150-items-by-state-1bd1)

18:33 JSTにmain `7150e07` の原稿と10/8〜11/15の39組を照合した。日英78ページをログインなしで閲覧し、Qiita 34本とdev.to 39本の著者・タイトル・本文、Zenn 5本の公開状態・表示本文・リンクを確認した。英語版39本のcanonicalと既刊38組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/43672304392)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/43684831563)／[39組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-15.json)

制作進捗表では61/90組が公開確認済み。残り29組の日本語版はQiita 25本、Zenn 4本。次は11/16のQiita（P11）、次のZennは11/21、最終予定は12/14。ART-39はDone、ART-1はIn Progress。[ART-39](https://app.plane.so/hiro-work/browse/ART-39/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-16の公開確認

P11「Planeの定期作業は、次回の起票と前回の未完了を分けて管理する」は12:26:11 JSTにQiitaで公開された（ID `880b4e5c4b3a2211f6ee`、09:00の目標から3時間26分11秒遅れ）。英語版は1秒後の12:26:12 JSTに公開された（dev.to ID `5044628`）。APIとHTMLのcanonicalはいずれもQiitaの公開URLを指している。[Qiita](https://qiita.com/hiro123/items/880b4e5c4b3a2211f6ee)／[dev.to](https://dev.to/hirodeath/plane-recurring-work-needs-two-checks-the-next-instance-and-unfinished-earlier-work-2c5n)

18:33 JSTにmain `5accc5f` の原稿と10/8〜11/16の40組を照合した。日英80ページをログインなしで閲覧し、Qiita 35本とdev.to 40本の著者・タイトル・本文、Zenn 5本の公開状態・表示本文・リンクを確認した。英語版40本のcanonicalと既刊39組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認に成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/43798167468)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/43815756126)／[40組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-16.json)

制作進捗表では62/90組が公開確認済み。残り28組の日本語版はQiita 24本、Zenn 4本。次は11/17のQiita（P12）、次のZennは11/21、最終予定は12/14。ART-40はDone、ART-1はIn Progress。[ART-40](https://app.plane.so/hiro-work/browse/ART-40/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-17の公開確認

P12「PlaneのIntakeを使う前に、受け入れ判断と作業の状態を分ける」は14:25:46 JSTにQiitaで公開された（ID `c90cab42c97015d63d9c`）。09:00の目標から5時間25分46秒遅れた。英語版は2秒後の14:25:48 JSTに公開され（dev.to ID `5054294`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/c90cab42c97015d63d9c)／[dev.to](https://dev.to/hirodeath/before-using-plane-intake-separate-the-triage-decision-from-the-work-state-262p)

18:27 JSTにmain `93efc35` の原稿と10/8〜11/17の41組を照合した。日英82ページをログインなしで閲覧し、Qiita 36本とdev.to 41本の著者・タイトル・本文、Zenn 5本の公開状態・表示本文・リンクを確認した。英語版41本のcanonicalと既刊40組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/44024038989)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/44041458343)／[41組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-17.json)

制作進捗表では63/90組が公開確認済み。残り27組の日本語版はQiita 23本とZenn 4本。次は11/18のQiita（P13）、次のZennは11/21、最終予定は12/14。ART-41はDone、ART-1はIn Progress。[ART-41](https://app.plane.so/hiro-work/browse/ART-41/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-18の公開確認（11/19 07:48 JST点検）

P13「PlaneのProject Templateには、固定する設定と毎回確認する値を分けて入れる」は11/18 13:52:15 JSTにQiitaで公開された（ID `8f4521097d2e25df5c20`）。09:00の目標から4時間52分15秒遅れた。英語版は1秒後の13:52:16 JSTに公開され（dev.to ID `5061737`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/8f4521097d2e25df5c20)／[dev.to](https://dev.to/hirodeath/separate-reusable-settings-from-per-project-decisions-in-plane-project-templates-bo3)

11/19 07:48 JSTにmain `bbe7249` の原稿と10/8〜11/18の42組を照合した。日英84ページをログインなしで閲覧し、Qiita 37本とdev.to 42本の著者・タイトル・本文、Zenn 5本の公開状態・表示本文・リンクを確認した。英語版42本のcanonicalと既刊41組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/44240271872)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/44257576437)／[42組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-18.json)

制作進捗表では64/90組が公開確認済み。残り26組の日本語版はQiita 22本とZenn 4本。11/19のQiita（O02）は09:00 JSTの公開予定で、点検時点では予定時刻前。次のZennは11/21、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-42をDone、ART-1をIn Progressとして記録し、運用Wikiも更新・読み戻し確認済み。[ART-42](https://app.plane.so/hiro-work/browse/ART-42/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-19の公開確認

O02「日英記事のcanonical URLは、原稿作成時と投稿応答後で確定方法が違う」は13:44:12 JSTにQiitaで公開された（ID `1b3443fc226334eeb599`）。09:00の目標から4時間44分12秒遅れた。英語版は1秒後の13:44:13 JSTに公開され（dev.to ID `5070264`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/1b3443fc226334eeb599)／[dev.to](https://dev.to/hirodeath/a-bilingual-articles-canonical-url-changes-from-a-draft-decision-to-an-api-result-4e95)

18:29 JSTにmain `5f66cfe` の原稿と10/8〜11/19の43組を照合した。日英86ページをログインなしで閲覧し、Qiita 38本とdev.to 43本の著者・タイトル・本文、Zenn 5本の公開状態・表示本文・リンクを確認した。英語版43本のcanonicalと既刊42組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/44460326712)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/44478249973)／[43組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-19.json)

制作進捗表では65/90組が公開確認済み。残り25組の日本語版はQiita 21本とZenn 4本。次は11/20のQiita（O04）、次のZennは11/21、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-43をDone、ART-1をIn Progressとして記録し、運用Wikiも更新・読み戻し確認済み。[ART-43](https://app.plane.so/hiro-work/browse/ART-43/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-20の公開確認

O04「記事ストックは何日分あるか。日英の組と媒体別の公開枠から数える」は13:35:14 JSTにQiitaで公開された（ID `473cf672ed36695ea711`）。09:00の目標から4時間35分14秒遅れた。英語版は2秒後の13:35:16 JSTに公開され（dev.to ID `5078736`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/473cf672ed36695ea711)／[dev.to](https://dev.to/hirodeath/how-many-days-of-article-stock-remain-count-bilingual-pairs-against-platform-slots-1h80)

18:31 JSTにmain `2f2d39c` の原稿と10/8〜11/20の44組を照合した。日英88ページをログインなしで閲覧し、Qiita 39本とdev.to 44本の著者・タイトル・本文、Zenn 5本の公開状態・表示本文・リンクを確認した。英語版44本のcanonicalと既刊43組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/44675395718)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/44692223982)／[44組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-20.json)

制作進捗表では66/90組が公開確認済み。残り24組の日本語版はQiita 20本とZenn 4本。次は11/21のZenn（P20）、11/22はQiita（O06）、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-44をDone、ART-1をIn Progressとして記録し、運用Wikiも更新・読み戻し確認済み。[ART-44](https://app.plane.so/hiro-work/browse/ART-44/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-21の公開確認

P20「Plane Cloudとセルフホストを、復元時に引き受ける作業から比べる」は13:29:49.292 JSTにZennで公開された（ID `649888`）。09:00の目標から約4時間29分49秒遅れた。英語版は13:30:16 JSTに公開され（dev.to ID `5085825`）、APIとHTMLのcanonicalはいずれもZennの公開URLと一致した。[Zenn](https://zenn.dev/hirodeath/articles/plane-cloud-self-host-comparison)／[dev.to](https://dev.to/hirodeath/comparing-plane-cloud-and-self-hosting-by-the-recovery-work-you-take-on-1c48)

18:37 JSTにmain `10a12ea` の原稿と10/8〜11/21の45組を照合した。日英90ページをログインなしで閲覧し、Qiita 39本とdev.to 45本の著者・タイトル・本文、Zenn 6本の公開状態・表示本文・リンクを確認した。英語版45本のcanonicalと既刊44組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/44866369179)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/44877988564)／[45組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-21.json)

P20の最初の本文比較は、ローカル点検処理が太字のMarkdown記号を除いていなかったため不一致になった。差分はその記号だけと確認し、コード内の文字を保持した正規化へ修正した。太字、インラインコード、コードフェンス、本文改変の検出、P20の表示本文の5ケースを確認し、P20の日英を再取得して照合した。他44組の成功結果は保持した。原稿・公開内容の修正や再投稿は行っていない。

制作進捗表では67/90組が公開確認済み。残り23組の日本語版はQiita 20本とZenn 3本。次は11/22のQiita（O06）、次のZennは11/28、最終予定は12/14。期限超過の未完了はなく、追加dispatchは不要だった。ART-45をDone、ART-1をIn Progressとして記録し、運用Wikiと機能一覧も更新・読み戻し確認済み。[ART-45](https://app.plane.so/hiro-work/browse/ART-45/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-22の公開確認

O06「GitHubの誤アカウントpushを防ぐ前提確認。hookの拒否と確認失敗を分ける」は12:43:08 JSTにQiitaで公開された（ID `6f8d24d9fc9c24ec80b4`）。09:00の目標から3時間43分8秒遅れた。英語版は1秒後の12:43:09 JSTに公開され（dev.to ID `5091584`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/6f8d24d9fc9c24ec80b4)／[dev.to](https://dev.to/hirodeath/check-github-identity-and-destination-before-pushing-a-hook-denial-is-only-part-of-the-check-17g7)

18:28 JSTにmain `9d66641` の原稿と10/8〜11/22の46組を照合した。日英92ページをログインなしで閲覧し、Qiita 40本とdev.to 46本の著者・タイトル・本文、Zenn 6本の公開状態・表示本文・リンクを確認した。英語版46本のcanonicalと既刊45組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/44981877340)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/44994562976)／[46組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-22.json)

制作進捗表では68/90組が公開確認済み。残り22組の日本語版はQiita 19本とZenn 3本。次は11/23のQiita（O08）、次のZennは11/28、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-46をDone、ART-1をIn Progressとして記録し、運用Wikiと機能一覧も更新・読み戻し確認済み。[ART-46](https://app.plane.so/hiro-work/browse/ART-46/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-23の公開確認

O08「Codexの長い作業を再開するとき、進捗件数を根拠ファイルから組み直す」は13:19:54 JSTにQiitaで公開された（ID `744207e9b50b429ca837`）。09:00の目標から4時間19分54秒遅れた。英語版は2秒後の13:19:56 JSTに公開され（dev.to ID `5097360`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/744207e9b50b429ca837)／[dev.to](https://dev.to/hirodeath/resume-a-long-codex-task-by-reconstructing-progress-from-its-evidence-files-4kal)

18:32 JSTにmain `76b352a` の原稿と10/8〜11/23の47組を照合した。日英94ページをログインなしで閲覧し、Qiita 41本とdev.to 47本の著者・タイトル・本文、Zenn 6本の公開状態・表示本文・リンクを確認した。英語版47本のcanonicalと既刊46組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/45111185722)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/45131104953)／[47組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-23.json)

制作進捗表では69/90組が公開確認済み。残り21組の日本語版はQiita 18本とZenn 3本。次は11/24のQiita（O11）、次のZennは11/28、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-47をDone、ART-1をIn Progressとして記録し、運用Wikiと機能一覧も更新・読み戻し確認済み。[ART-47](https://app.plane.so/hiro-work/browse/ART-47/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

運用Wikiの初回更新はHTTP 413で拒否された。再取得で未更新と確認し、送信HTMLからエディターのclass・data属性だけを除いて再送した。本文と141件のリンクは保持され、更新後の読み戻しも一致した。記事の公開処理への影響はない。

### 2026-11-24の公開確認

O11「ゲームの旧試作をarchiveへ移す。コードの保存と現在の起動対象を別々に確認する」は16:17:23 JSTにQiitaで公開された（ID `587233a9aae250422bfe`）。09:00の目標から7時間17分23秒遅れた。英語版は2秒後の16:17:25 JSTに公開され（dev.to ID `5105849`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/587233a9aae250422bfe)／[dev.to](https://dev.to/hirodeath/archive-retired-game-prototypes-while-checking-what-the-current-build-actually-launches-4lpn)

18:36 JSTにmain `b547b4d` の原稿と10/8〜11/24の48組を照合した。日英96ページをログインなしで閲覧し、Qiita 42本とdev.to 48本の著者・タイトル・本文、Zenn 6本の公開状態・表示本文・リンクを確認した。英語版48本のcanonicalと既刊47組のID・初回公開日時も一致した。本日の公開runは1件で、テスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/45346819848)／[48組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-24.json)

制作進捗表では70/90組が公開確認済み。残り20組の日本語版はQiita 17本とZenn 3本。次は11/25のQiita（O14）、次のZennは11/28、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-48をDone、ART-1をIn Progressとして記録し、運用Wiki・機能一覧・Projectの次回Zenn日付も更新・読み戻し確認済み。[ART-48](https://app.plane.so/hiro-work/browse/ART-48/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-25の公開確認

O14「日英33イベントの確認表を再生成する。イベント数が合っても会話は抜ける」は14:50:13 JSTにQiitaで公開された（ID `31e053b830bb382ad2dc`）。09:00の目標から5時間50分13秒遅れた。英語版は2秒後の14:50:15 JSTに公開され（dev.to ID `5113529`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/31e053b830bb382ad2dc)／[dev.to](https://dev.to/hirodeath/regenerate-a-33-event-bilingual-review-table-matching-event-counts-can-still-hide-missing-dialogue-k22)

18:38 JSTにmain `d4261d9` の原稿と10/8〜11/25の49組を照合した。日英98ページをログインなしで閲覧し、Qiita 43本とdev.to 49本の著者・タイトル・本文、Zenn 6本の公開状態・表示本文・リンクを確認した。英語版49本のcanonicalと既刊48組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/45556297594)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/45575579314)／[49組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-25.json)

制作進捗表では71/90組が公開確認済み。残り19組の日本語版はQiita 16本とZenn 3本。次は11/26のQiita（P04）、次のZennは11/28、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-49をDone、ART-1をIn Progressとして記録し、運用Wikiと機能一覧も更新・読み戻し確認済み。[ART-49](https://app.plane.so/hiro-work/browse/ART-49/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-26の公開確認

P04「Planeの「確認待ち」をどのグループへ置くか。3プロジェクトの状態を点検する」は14:40:21 JSTにQiitaで公開された（ID `0dc8ae7f9c437db797f9`）。09:00の目標から5時間40分21秒遅れた。英語版は1秒後の14:40:22 JSTに公開され（dev.to ID `5121757`）、APIとHTMLのcanonicalはいずれもQiitaの公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/0dc8ae7f9c437db797f9)／[dev.to](https://dev.to/hirodeath/choosing-a-plane-state-group-for-work-that-is-waiting-for-verification-3563)

18:34 JSTにmain `04d1cf7` の原稿と10/8〜11/26の50組を照合した。日英100ページをログインなしで閲覧し、Qiita 44本とdev.to 50本の著者・タイトル・本文、Zenn 6本の公開状態・表示本文・リンクを確認した。英語版50本のcanonicalと既刊49組のID・初回公開日時も一致した。公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/45763102022)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/45780392510)／[50組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-26.json)

制作進捗表では72/90組が公開確認済み。残り18組の日本語版はQiita 15本とZenn 3本。次は11/27のQiita（P09）、次のZennは11/28、最終予定は12/14。期限超過の未完了はなく、追加dispatch・再投稿は行っていない。ART-50をDone、ART-1をIn Progressとして記録し、運用Wikiと機能一覧も更新・読み戻し確認済み。[ART-50](https://app.plane.so/hiro-work/browse/ART-50/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-27の公開確認

P09「PlaneのModuleをバージョン単位にする前に、配布物の識別情報を分けておく」は14:34:31 JSTにQiitaで公開された（ID `faad87b314d8c7111a04`）。09:00の目標から5時間34分31秒遅れた。英語版は1秒後の14:34:32 JSTに公開され（dev.to ID `5129833`）、APIとHTMLのcanonicalはいずれも日本語版の公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/faad87b314d8c7111a04)／[dev.to](https://dev.to/hirodeath/a-version-named-plane-module-still-needs-evidence-identifying-the-tested-build-13ip)

18:33 JSTにmain `fe6accd` の原稿と10/8〜11/27の51組を照合した。日英102ページをログインなしで閲覧し、Qiita 45本・Zenn 6本・dev.to 51本の公開APIと実ページを確認した。英語版51本のcanonical、既刊50組のID・初回公開日時が一致した。予約実行の公開・再確認の両runでテスト12件と日英の公開確認が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/45946596332)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/45964401867)／[51組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-27.json)

現行mainの制作進捗表では73/90組が公開確認済み。残り17組の日本語版はQiita 14本とZenn 3本。次は11/28のZenn（T19）。期限超過の未完了はなく、公開は予約実行で完了した。ART-51をDone、ART-1をIn Progressとして記録し、運用Wikiと機能一覧を読み戻した。[ART-51](https://app.plane.so/hiro-work/browse/ART-51/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-28の公開確認

T19「Client境界を増やすとbundleは増えるか。境界1か所と2か所を実際に比べる」は14:11:32.918 JSTにZennで公開された（ID 649901）。09:00の目標から5時間11分32.918秒遅れた。英語版は14:12:01 JSTに公開された（dev.to ID 5136750）。APIとHTMLのcanonicalはいずれも日本語版の公開URLと一致した。[Zenn](https://zenn.dev/hirodeath/articles/rsc-client-boundary-bundle)／[dev.to](https://dev.to/hirodeath/do-more-client-boundaries-mean-more-javascript-comparing-one-entry-with-two-2ahm)

18:37 JSTにmain `3ef8528` の原稿と10/8〜11/28の52組を照合した。日英104ページを認証なしで取得し、Qiita 45本・Zenn 7本・dev.to 52本の公開APIと実ページを確認した。既刊51組のID・初回公開日時と、英語52本のAPI・HTMLのcanonicalが一致した。公開と再確認の両runでテスト12件と日英公開検証が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/46110944454)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/46122135026)／[52組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-28.json)

制作進捗表では74/90組が公開確認済み。残り16組は日本語のQiita 14本とZenn 2本。次は11/29のQiita（P16）、次のZennは12/5、最終予定は12/14。期限超過の未完了はなく、公開は予約実行で完了した。ART-52をDone、ART-1をIn Progressとして記録した。[ART-52](https://app.plane.so/hiro-work/browse/ART-52/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-29の公開確認

P16「Codexへ渡すPlaneの本文には、完了条件と確認結果を別々に残す」は13:11:52 JSTにQiitaで公開された（ID 26630a80a59741cd4f51）。09:00の目標から4時間11分52秒遅れた。英語版は1秒後の13:11:53 JSTに公開された（dev.to ID 5142448）。英語版の公開APIとHTMLのcanonicalは日本語版の公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/26630a80a59741cd4f51)／[dev.to](https://dev.to/hirodeath/separate-acceptance-criteria-from-verification-results-in-plane-work-handed-to-codex-244p)

18:33 JSTにmain `0195651` の原稿と10/8〜11/29の53組を照合した。日英106ページをログインせず取得し、Qiita 46本・Zenn 7本・dev.to 53本の公開APIと実ページを確認した。既刊52組のIDと初回公開日時、英語53本のcanonicalが一致した。公開と再確認の両runでテスト12件と日英の公開検証が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/46223707115)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/46237086848)／[53組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-29.json)

制作進捗表では75/90組が公開確認済み。残り15組は日本語のQiita 13本とZenn 2本。次は11/30のQiita（P18）、次のZennは12/5、最終予定は12/14。期限超過の未完了はなく、公開は予約実行で完了した。ART-53をDone、ART-1をIn Progressとして記録した。[ART-53](https://app.plane.so/hiro-work/browse/ART-53/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-11-30の公開確認

P18「Planeで個人開発を止めるとき、CancelledとArchiveに何を残すか」は13:45:03 JSTにQiitaで公開された（ID 6db028e5a0368b9f4ff2）。09:00の目標から4時間45分3秒遅れた。英語版は1秒後の13:45:04 JSTに公開された（dev.to ID 5148808）。英語版の公開APIとHTMLのcanonicalは日本語版の公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/6db028e5a0368b9f4ff2)／[dev.to](https://dev.to/hirodeath/what-to-record-before-cancelling-or-archiving-personal-work-in-plane-4jge)

18:33 JSTにmain `7c5a34e` の原稿と10/8〜11/30の54組を照合した。日英108ページをログインせず取得し、Qiita 47本・Zenn 7本・dev.to 54本の公開APIと実ページを確認した。既刊53組のIDと初回公開日時、英語54本のcanonicalが一致した。公開と再確認の両runでテスト12件と日英の公開検証が成功した。[公開run](https://github.com/takahiro-saeki/articles/actions/runs/46355199901)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/46378502137)／[54組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-11-30.json)

制作進捗表では76/90組が公開確認済み。残り14組は日本語のQiita 12本とZenn 2本。次は12/1のQiita（O23）、次のZennは12/5、最終予定は12/14。期限超過の未完了はなく、公開は予約実行で完了した。ART-54をDone、ART-1をIn Progressとして記録した。[ART-54](https://app.plane.so/hiro-work/browse/ART-54/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-12-01の公開回復・確認

18:30 JSTの点検時点で12/1の予約runは未開始だった。実行中のrunと保存済みIDがなく、Qiitaとdev.toの本人アカウントの記事一覧に同一原稿がないことを確認し、対象日を指定して既存workflowを1回実行した。入力は `date=2026-12-01` と `dry_run=false`。

O23「日程の貼り付け取込を再実行すると何が起きるか。実コードで境界を調べる」は18:31:46 JSTにQiitaで公開された（ID f9df7cb0183f14afb987）。09:00の目標から9時間31分46秒遅れた。英語版は18:31:47 JSTに公開された（dev.to ID 5158189）。公開APIとHTMLのcanonicalは日本語版の実公開URLと一致した。[Qiita](https://qiita.com/hiro123/items/f9df7cb0183f14afb987)／[dev.to](https://dev.to/hirodeath/what-happens-when-a-pasted-schedule-import-is-run-again-51ef)

18:33 JSTに照合を完了した。10/8〜12/1の55組について、日英110ページをログインせず取得し、Qiita 48本・Zenn 7本・dev.to 55本の公開APIと実ページを照合した。既刊54組は公開前から変更がなく、IDと初回公開日時も前回と一致した。復旧runのテスト12件と日英の公開検証が成功した。main `791a4fc` に公開IDとverifiedを保存済み。既刊を重複照合した際のQiita API 403はレート制限と確認し、その前に成功した同じ点検内の既刊54組の結果を採用した。[復旧run](https://github.com/takahiro-saeki/articles/actions/runs/46617346710)／[55組の点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-01.json)

制作進捗表では77/90組が公開確認済み。残り13組は日本語のQiita 11本とZenn 2本。次は12/2のQiita（O24）、次のZennは12/5、最終予定は12/14。期限超過の未完了はなく、ART-55をDone、ART-1をIn Progressとして記録した。[ART-55](https://app.plane.so/hiro-work/browse/ART-55/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)

### 2026-12-02の公開点検・復旧失敗

12/2分の予約runは00:56 JSTに始まり、09:00 JSTまでの待機中にキャンセルされた。公開工程は未実行。Gitに保存されたIDはなく、Qiitaの本人記事検索とdev.toの本人・公開一覧に同一記事が見つからず、実行中のrunがないことを確認した。[予約run](https://github.com/takahiro-saeki/articles/actions/runs/46685205688)

対象日と dry_run=false を指定して18:39 JSTに1回再実行した。テスト12件は成功したが、公開工程のAPI呼び出しは3回とも30秒でタイムアウトした。Gitの保存工程終了後もQiita ID、dev.to ID、verifiedは未記録。[復旧run](https://github.com/takahiro-saeki/articles/actions/runs/46853191229)

再実行後のQiita検索にも該当記事は出ず、本人APIの読み取りはタイムアウトした。Qiita側で投稿を受け付けたか確定できず、日英公開URL・公開日時・canonicalは未確認。dev.toの本人・公開一覧に英語版はなかった。重複を防ぐため、同日分の追加起動は保留した。

制作進捗表の公開確認は77/90組。10/8〜12/1の55組は前回の公開証拠を照合し、本文・既存ID・公開日時に変更はなかった。期限超過はO24の1組。12/3のQiitaと12/5のZennの予約は有効のまま。Qiitaへの通信障害が続けば12/3分も遅れる可能性がある。[点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-02.json)／[ART-56](https://app.plane.so/hiro-work/browse/ART-56/)

### 2026-12-02の公開復旧完了

22:35 JSTにQiitaの本人・公開一覧でO24を1件ずつ確認した。日本語版は先の復旧run中の18:40:15 JSTに公開されていた（ID 73df5e1af2661ccb7a9a）。認証なしのAPI・実ページを原稿と照合し、既存IDをmain d895264 に保存した。 [日本語版](https://qiita.com/hiro123/items/73df5e1af2661ccb7a9a)／[先の復旧run](https://github.com/takahiro-saeki/articles/actions/runs/46853191229)

保存済みQiita IDで対象日のworkflowを1回実行した。日英とも認証なしの実ページ・APIがHTTP 200。公開APIの本文・タイトル・著者がmain 675e8b2 と一致し、英語のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。英語版は22:37:14 JSTに公開された（ID 5167824）。公開確認runのテストは12/12件成功。 [英語版](https://dev.to/hirodeath/making-a-dashboard-react-to-audio-checking-rms-and-frequency-bins-in-real-code-4cck)／[公開確認run](https://github.com/takahiro-saeki/articles/actions/runs/46893408473)

公開確認は78/90組。10/8〜12/2の期日到来56組に未完了はない。残り12組はQiita 10本とZenn 2本。次は12/3のQiita、次回Zennは12/5、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-02.json)／[ART-56](https://app.plane.so/hiro-work/browse/ART-56/)

### 2026-12-03の公開復旧・確認

12/3の予約runは03:47と06:26 JSTに開始し、いずれも09:00 JSTを待つ工程でキャンセルされた。公開工程は未実行。実行中のrunと保存済みIDがなく、Qiitaとdev.toの本人・公開一覧に同一原稿がないことを確認し、対象日と dry_run=false を指定して1回再実行した。 [予約run 1](https://github.com/takahiro-saeki/articles/actions/runs/46943926651)／[予約run 2](https://github.com/takahiro-saeki/articles/actions/runs/46974343650)

T03はQiitaで18:28:19 JST、dev.toで18:28:20 JSTに公開。日英の認証なしAPI・実ページはHTTP 200。APIの本文・タイトル・著者がmain bc1f2f8 と一致し、英語のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。復旧runはテスト12件と日英公開検証に成功した。 [Qiita](https://qiita.com/hiro123/items/dcc8e7e0ce2d375adb4c)／[dev.to](https://dev.to/hirodeath/unknown-does-not-validate-an-api-response-comparing-any-assertions-and-runtime-checks-3agl)／[復旧run](https://github.com/takahiro-saeki/articles/actions/runs/47076314575)

公開確認は79/90組。10/8〜12/3の期日到来57組に未完了はない。12/2までの56組は前回の公開証拠と照合し、本文・公開ID・公開日時に変更はなかった。残り11組はQiita 9本とZenn 2本。次は12/4のQiita、次回Zennは12/5、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-03.json)／[ART-57](https://app.plane.so/hiro-work/browse/ART-57/)

### 2026-12-04の公開確認

T26は09:59 JST開始の予約runで公開された。Qiitaは09:59:25 JST、dev.toは09:59:27 JST公開。先行する予約runはキャンセルされており、点検からの追加実行は0回。 [Qiita](https://qiita.com/hiro123/items/08005cf88821e35ec5df)／[dev.to](https://dev.to/hirodeath/choose-between-expo-securestore-and-asyncstorage-by-secrecy-and-recovery-needs-1h9n)／[予約run](https://github.com/takahiro-saeki/articles/actions/runs/47239852828)

2026-12-04 18:28 JSTに認証なしの日英実ページ・APIを取得し、両方でHTTP 200を確認した。APIの本文・タイトル・著者がmain 1cef380 と一致し、英語のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。予約runのテストは12/12件成功。

公開確認済み80/90組。10/8〜12/4の期日到来58組に未完了はない。12/3までの57組は前回の証拠と照合し、本文、既存ID、公開日時に変更はなかった。残り10組はQiita 8本とZenn 2本。次回Zennは12/5、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-04.json)／[ART-58](https://app.plane.so/hiro-work/browse/ART-58/)

### 2026-12-05の公開確認

T21は13:53 JST開始の予約runで公開された。Zennは13:53:40 JST、dev.toは13:54:07 JST公開。16:35 JST開始の予約runでも同じ公開URLを確認した。点検からの追加実行は0回。 [Zenn](https://zenn.dev/hirodeath/articles/nextjs-cache-response-experiment)／[dev.to](https://dev.to/hirodeath/distinguishing-nextjs-16-caches-with-responses-and-origin-request-counts-33nf)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/47480995419)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/47494775197)

2026-12-05 18:28 JSTに認証なしの日英実ページとAPIがHTTP 200を返すことを確認した。Zennのタイトル、著者、公開日時、本文冒頭と英語版のタイトル、著者、本文を照合した。英語版のAPIとHTMLのcanonicalはZennの実公開URLに一致した。予約runはそれぞれテスト12件に成功した。

公開確認済み81/90組。10/8〜12/5の期日到来59組に未完了はない。12/4までの58組は前回の証拠と本文、公開ID、公開日時が一致した。残り9組はQiita 8本とZenn 1本。次は12/6のQiita、次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-05.json)／[ART-59](https://app.plane.so/hiro-work/browse/ART-59/)

### 2026-12-06の公開確認

T27は13:30 JST開始の予約runで公開された。Qiitaは13:30:44 JST、dev.toは13:30:45 JST公開。16:21 JST開始の予約runでも同じ公開URLを確認した。点検からの追加実行は0回。 [Qiita](https://qiita.com/hiro123/items/e681d925e1061df3e6ee)／[dev.to](https://dev.to/hirodeath/distinguish-expo-fcm-and-apns-tokens-by-the-api-that-accepts-them-18oh)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/47608553897)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/47622491231)

2026-12-06 18:28 JSTに認証なしの実ページと公開APIが日英ともHTTP 200を返すことを確認した。APIの本文、タイトル、著者はmain b816906 と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。予約runはそれぞれテスト12件に成功した。

公開確認済み82/90組。10/8〜12/6の期日到来60組に未完了はない。12/5までの59組は前回の証拠と本文、公開ID、公開日時が一致した。残り8組はQiita 7本とZenn 1本。次は12/7のQiita、次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-06.json)／[ART-60](https://app.plane.so/hiro-work/browse/ART-60/)

### 2026-12-07の公開確認

T30は13:51 JST開始の予約runで公開された。Qiitaは13:51:49 JST、dev.toは13:51:50 JST公開。16:56 JST開始の予約runでも同じ公開URLを確認した。点検からの追加実行は0回。 [Qiita](https://qiita.com/hiro123/items/d2770ae630290a9dad8e)／[dev.to](https://dev.to/hirodeath/an-aasa-200-response-is-not-enough-compare-the-development-app-id-and-url-paths-58fa)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/47752179446)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/47775918240)

2026-12-07 18:36 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。APIの本文、タイトル、著者がmain 9145a36 と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。公開と再確認の両runでテスト12件ずつ成功した。

公開確認済み83/90組。10/8〜12/7の期日到来61組に未完了はない。12/6までの60組は前回の証拠と本文、既存ID、公開日時が一致した。残り7組はQiita 6本とZenn 1本。次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-07.json)／[ART-61](https://app.plane.so/hiro-work/browse/ART-61/)

### 2026-12-08の公開確認

T33は17:48 JST開始の予約runで公開された。Qiitaは17:48:25 JST、dev.toは17:48:26 JST公開。日本語の09:00 JST目標から8時間48分遅れた。点検からの追加実行は0回。 [Qiita](https://qiita.com/hiro123/items/c89a5579e45e6a71627a)／[dev.to](https://dev.to/hirodeath/distinguish-eas-build-submit-and-update-by-what-exists-after-success-1fcm)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/48023054175)

2026-12-08 18:35 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。APIの本文、タイトル、著者がmain b743710 と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。予約runでテスト12件が成功し、両言語の公開検証が完了した。

公開確認済み84/90組。10/8〜12/8の期日到来62組に未完了はない。12/7までの61組は前回の証拠と本文、既存ID、公開日時が一致した。残り6組はQiita 5本とZenn 1本。次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-08.json)／[ART-62](https://app.plane.so/hiro-work/browse/ART-62/)

### 2026-12-09の公開確認

T29は17:11 JST開始の予約runで公開された。Qiitaは17:11:41 JST、dev.toは17:11:42 JST公開。日本語の09:00 JST目標から8時間11分遅れた。点検からの追加実行は0回。 [Qiita](https://qiita.com/hiro123/items/6f37cff4865b19f17f73)／[dev.to](https://dev.to/hirodeath/expo-router-initial-urls-and-runtime-url-events-follow-different-paths-4ma6)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/48258548504)

2026-12-09 18:36 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。APIの本文、タイトル、著者がmain 420cec6 と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。予約runでテスト12件が成功し、両言語の公開検証が完了した。

公開確認済み85/90組。10/8〜12/9の期日到来63組に未完了はない。12/8までの62組は前回の証拠と本文、既存ID、公開日時が一致した。残り5組はQiita 4本とZenn 1本。次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-09.json)／[ART-63](https://app.plane.so/hiro-work/browse/ART-63/)

### 2026-12-10の公開確認

18:34 JSTの点検時点でT32の予約runが未開始だった。公開先の両アカウントとGitの保存済みIDを確認し、18:35 JSTに12/10分の公開を1回実行した。Qiitaは18:35:56 JST、dev.toは18:35:57 JST公開。 [Qiita](https://qiita.com/hiro123/items/57d62e31222ed4a05a80)／[dev.to](https://dev.to/hirodeath/react-native-appstate-inactive-background-and-focus-are-different-signals-3k7m)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/48516163072)

2026-12-10 18:37 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。APIの本文、タイトル、著者がmain a56fd44 と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。手動runでテスト12件が成功し、両言語の公開検証が完了した。

公開確認済み86/90組。10/8〜12/10の期日到来64組に未完了はない。12/9までの63組は前回の証拠と本文、既存ID、公開日時が一致した。残り4組はQiita 3本とZenn 1本。次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-10.json)／[ART-64](https://app.plane.so/hiro-work/browse/ART-64/)

### 2026-12-11の公開確認

18:35 JSTの点検時点でT35の予約runが未開始だった。公開先の両アカウントとGitの保存済みIDを確認し、18:36 JSTに12/11分の公開を1回実行した。Qiitaは18:36:41 JST、dev.toは18:36:42 JST公開。 [Qiita](https://qiita.com/hiro123/items/b9dbf744b7a66aa6238d)／[dev.to](https://dev.to/hirodeath/a-loaded-font-is-not-enough-to-hide-the-expo-splash-screen-4efc)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/48755687873)

2026-12-11 18:38 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。APIの本文、タイトル、著者がmain 4207021 と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。手動runでテスト12件が成功し、両言語の公開検証が完了した。

公開確認済み87/90組。10/8〜12/11の期日到来65組に未完了はない。12/10までの64組は前回の証拠と本文、既存ID、公開日時が一致した。残り3組はQiita 2本とZenn 1本。次回Zennは12/12、最終予定日は12/14。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-11.json)／[ART-65](https://app.plane.so/hiro-work/browse/ART-65/)

### 2026-12-12の公開確認

12/12分T34は21:40 JST開始の予約runで公開された。Zennは21:40:35 JST、dev.toは21:41:02 JST公開。12/12 23:42 JST開始の予約runでも同じURLを確認した。 [Zenn](https://zenn.dev/hirodeath/articles/eas-update-error-recovery-boundary)／[dev.to](https://dev.to/hirodeath/what-eas-update-error-recovery-can-roll-back-seven-ios-pipeline-cases-51hf)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/48975338061)／[再確認run](https://github.com/takahiro-saeki/articles/actions/runs/48987008462)

2026-12-13 07:30 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。Zennの公開状態・タイトル・著者・公開日時を照合し、公開ページと公開APIの本文HTMLが一致した。英語本文とタイトルはmain 5172dbc、英語版のAPIとHTMLのcanonicalはZennの実公開URLと一致した。公開・再確認の両runでテスト12件ずつが成功した。

公開確認済み88/90組。10/8〜12/12の期日到来66組に未完了はない。12/11までの65組は前回の証拠と本文、既存ID、公開日時が一致した。Zennの予定9本を確認済み。残りは12/13・12/14のQiitaとdev.to各2本。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-12.json)／[ART-66](https://app.plane.so/hiro-work/browse/ART-66/)

### 2026-12-13の公開確認

18:32 JSTの点検時点でT41の予約runが未開始だった。公開先の両アカウントとGitの保存済みIDを確認し、18:33 JSTに12/13分の公開を1回実行した。Qiitaは18:33:28 JST、dev.toは18:33:29 JST公開。 [Qiita](https://qiita.com/hiro123/items/42c6272ab9d80130f7bf)／[dev.to](https://dev.to/hirodeath/after-a-worker-returns-202-with-waituntil-where-do-failure-and-completion-show-up-4lnh)／[公開run](https://github.com/takahiro-saeki/articles/actions/runs/49093265469)

2026-12-13 18:34 JSTに認証なしの日英実ページと公開APIでHTTP 200を確認した。APIの本文、タイトル、著者がmain 1c98b4c と一致し、英語版のAPIとHTMLのcanonicalはQiitaの実公開URLに一致した。手動runでテスト12件が成功し、両言語の公開検証が完了した。

公開確認済み89/90組。10/8〜12/13の期日到来67組に未完了はない。12/12までの66組は前回の証拠と本文、既存ID、公開日時が一致した。残りは12/14のQiitaとdev.toの1組。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-13.json)／[ART-67](https://app.plane.so/hiro-work/browse/ART-67/)

### 2026-12-14の公開確認と全件完了

12/14分T43の予約runは18:27 JSTの点検時点で未開始だった。公開先と既存IDを確認し、18:28 JSTに12/14分を1回実行した。Qiitaは18:28:20 JST、dev.toは18:28:22 JSTに公開された。 [Qiita](https://qiita.com/hiro123/items/04e2678cbd7e2fc6c588)／[dev.to](https://dev.to/hirodeath/deleting-a-workers-cache-did-not-change-the-response-separate-browser-storage-from-worker-storage-3ean)／[回復run](https://github.com/takahiro-saeki/articles/actions/runs/49254485071)

2026-12-14 18:30 JSTまでに日英90組・180ページと公開APIを認証なしで照合した。英語90本のcanonicalはそれぞれの日本語公開URLと一致した。12/14分は公開APIの本文・タイトル・著者・保存された記事IDを確認し、手動runでテスト12件が成功した。

90/90組の公開確認が完了した。日本語はQiita 62本とZenn 28本、英語はdev.to 90本。10/8以降の68組と、それ以前の22組を照合し、未完了・期限超過・今後の公開予定は0組。10/17以降の毎週土曜に予定したZenn 9本も公開を確認した。 [点検記録](../../../production/2026-09/scheduling/publication-check-2026-12-14.json)／[ART-68](https://app.plane.so/hiro-work/browse/ART-68/)／[ART-1](https://app.plane.so/hiro-work/browse/ART-1/)
