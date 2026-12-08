ORRERY JAPAN MARKET HUD v3

今回の更新：
- LONG-TERM画面をユーザー選定の14銘柄に固定
- 43銘柄のWATCH LISTはそのまま維持
- 2026年11月20日時点で確認できた最新決算の要点と、A/B/Cの暫定評価・注意点を表示
- PER/PBR/ROE/配当利回りなど、同一基準日で未確認の数値は空欄のまま（推測で補完しない）

A/B/Cは業績・事業特性を中心とした一次評価で、株価水準を含む売買推奨ではありません。株価データは未接続です。

GitHub Pagesへの反映：ZIPを展開し、index.html / manifest.webmanifest / sw.js / README.md をリポジトリのルートに上書きアップロードしてCommit changesしてください。


今回の更新（TradingView無料ティッカー帯）:
- MAIN MONITOR上部にTradingView公式ティッカー帯を追加
- 43銘柄を登録（東証銘柄はTSE、米国銘柄はNYSE/AMEX指定）
- 東証銘柄は無料データで原則20分遅延
- ティッカー帯の表示と、ORRERY内部の表・アラート・売買シグナルは別機能。内部APIは未接続
- GitHub Pagesでは index.html / sw.js を上書きしてCommit changes
- Service Workerキャッシュをorrery-v6へ更新
