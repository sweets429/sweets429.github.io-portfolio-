# アーキテクチャの整理(構成図の元メモ)

ポートフォリオ用の構成図を作るための、依存関係の整理。コードの確認結果に基づく。

## 1. アセンブリ(層)と依存の向き

| 層 | asmdef | 参照できるもの | 役割 |
|---|---|---|---|
| Core | `KotobaBattle.Core`(`noEngineReferences`) | なし(純C#) | ルール・AI・DDA・ログの形式。Unity に依存しない |
| Game | `KotobaBattle.Game` | Core、Unity | 入力・表示・ライフサイクル。Core のインターフェースの実装(保存・ログ出力)も置く |
| Editor | `KotobaBattle.Editor` | Core のみ | 辞書変換、Sorting Layer 登録など |
| Tests | `KotobaBattle.Tests.EditMode` | Core(必要に応じて) | EditMode テスト |

依存は、Game → Core の一方向。Core は Game を知らない。

## 2. Core の内部(責務のまとまり)

| まとまり | 主な型 | 一言 |
|---|---|---|
| 盤面生成 | `Board`、`BoardGenerator`、`PlayableWordSolver`、`WordPlanter`、`LetterWeightTable` | 解ける盤面を、シードから決定的に作る |
| 提出の判定 | `SubmissionJudge`、`WordDictionary`、`KanaNormalizer` | なぞった並びが語として成立するか判定 |
| ポイントとおじゃま | `PointCalculator`、`PointStock`、`JunkApplier`、`MarkAssigner`、`TileStateTable` | 語のポイント、ストック、おじゃま化 |
| 対戦の本体 | `BattleSession`、`BattleEvent`、`BattleSetup` | 1人分の戦闘状態。`Tick` / `Submit` / `ReceiveJunk` の3操作 |
| 操作する主体 | `IPlayerAgent`、`HumanAgent`、`CpuBrain`、`SessionDriver` | 人間もCPUも同じ入口 |
| CPU の頭脳 | `CpuProfile`、`CpuSkillCurve`、`CandidateEvaluator`、`CandidateSelector`、`ThinkTimeModel`、`TilePool` | スキル値から行動を決める |
| 連戦と DDA | `RunSession`、`IDifficultyController`、`FixedLadderController`、`AdaptiveController`、`TargetWinRateController`、`IRunScoring`、`PlayerModel`、`SkillEstimator` | 連戦の進行と、次の相手の強さの決定 |
| ログ | `ILogSink`、`LogRecorder`、`LogRecord`、`JsonBuilder` | 1行ずつ JSON Lines を作って、出力先へ渡す |
| ヘッドレス | `HeadlessMatch`、`CpuMatchRunner` | Unity なしの対戦 |

## 3. Core の「差し替え口」(インターフェース)

| インターフェース | 実装(Core) | 実装(Game など) | 意味 |
|---|---|---|---|
| `IBattleView` | `BattleSession` | | 戦闘状態の読み取り専用の見え方 |
| `IPlayerAgent` | `HumanAgent`、`CpuBrain` | (将来: ネットワーク相手) | セッションを操作する主体 |
| `ITraceSource` | `CpuBrain` ほか | `TraceInput` 経由のもの | 「いまどの文字をなぞっているか」を教える |
| `IDifficultyController` | `FixedLadder`、`Adaptive`、`TargetWinRate` | | 次の相手の強さを決める |
| `IRunScoring` | `SkillSumScoring` | | スコアの式 |
| `ILogSink` | (テスト用のメモリ出力) | `FileLogSink` | ログの書き出し先 |
| `IPlayerModelStore` | | `JsonFilePlayerModelStore` | 推定値の保存先 |

## 4. Game の主な流れ

1. `TraceInput`(新 Input System)が、なぞったタイルIDの並びを作る。
2. 指を離すと、`HumanAgent.Release(ids, now)` に渡す。
3. `SessionDriver.Advance(now)` が、`BattleSession.Tick` と `Submit` を進める。
4. `BattleSession` が溜めた `BattleEvent` を、`PrototypeGame` が取り出し、各 View に反映する(`BoardView`、`StockMeterView`、`PayoutGateView`、`CharacterHpView`、`TracedWordView` など)。
5. 相手側(CPU)も、同じ `BattleSession` と `SessionDriver` で動く。送出は互いの `ReceiveJunk` につなぐ。相手の盤面は、`OpponentBoardMirror` が `BattleEvent` と `ITraceSource` を読んで映す。
6. 連戦の画面遷移は、`RunFlowController`(`DontDestroyOnLoad`)が持ち、`TitleScreen`、`ResultScreen`、`RunStatusView` が表示する。

## 5. 構成図(Mermaid)

GitHub 上の README やリポジトリのビューでは、そのまま図になる。GitHub Pages(Jekyll の minimal テーマ)では描画されないので、ポートフォリオのページには、画像に書き出して載せる(mermaid.live で書き出せる)。

```mermaid
flowchart TB
  subgraph Game["Game(Unity: 入力・表示・ライフサイクル)"]
    TI[TraceInput]
    PG["PrototypeGame(組み立て役)"]
    V["Views(盤面・ゲージ・HP・板)"]
    OM[OpponentBoardMirror]
    RF[RunFlowController]
    FS[FileLogSink]
    PS[JsonFilePlayerModelStore]
  end
  subgraph Core["Core(純C#: UnityEngine を参照しない)"]
    HA[HumanAgent]
    CB[CpuBrain]
    SD[SessionDriver]
    BS[BattleSession]
    EV[(BattleEvent)]
    RS[RunSession]
    DC["IDifficultyController<br/>固定 / 余裕ベース / 目標勝率"]
    SE[SkillEstimator / PlayerModel]
    HM[HeadlessMatch]
    LS[ILogSink]
    MS[IPlayerModelStore]
  end
  TI --> HA
  HA --> SD
  CB --> SD
  SD --> BS
  BS --> EV
  EV --> PG
  PG --> V
  EV --> OM
  RF --> RS
  RS --> DC
  RS --> SE
  HM --> BS
  HM --> CB
  FS -.実装.-> LS
  PS -.実装.-> MS
```

## 6. 面接で聞かれたときの答え(要点)

- **なぜ Core を分けたか**: テストの速さ(Unity 不要)、決定的なシミュレーション、将来のオンライン対戦への流用。
- **時刻を引数にした理由**: `Time.time` に依存すると、ヘッドレスで時間を進められず、再現性のあるテストも書けない。
- **インターフェースを切った理由**: 難易度の決め方やログの出力先を、比較実験・テストのために差し替える必要があった。
- **いまの弱点**: `PrototypeGame` が大きい。`RunFlowController.Instance` のシングルトン。`Shader.Find`。見た目の一部がコード生成。

## 7. 公開前に確認する項目

- `noEngineReferences` が、Core の asmdef で有効になっているか(`Core/*.asmdef` を開いて確認)。
- テストの件数と全件成功(Unity Test Runner を実行して、スクリーンショット)。
- ファイル数・テスト数の記載が、最新のリポジトリと合っているか。
