# Research: sources/bpf-next/net/mac80211/agg-tx.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/agg-tx.c`
- Purpose: TX-side A-MPDU negotiation and teardown, covering ADDBA request/response exchange, driver callbacks, queue gating, pending-frame splicing, and timeout-driven cleanup.
- Important symbols: `ieee80211_start_tx_ba_session()`, `__ieee80211_stop_tx_ba_session()`, `ieee80211_process_addba_resp()`, exported BAR/start/stop callbacks, and queue helpers like `ieee80211_stop_queue_agg()` / `ieee80211_agg_splice_packets()`.
- Dependencies: `driver-ops`, `wme.h`, station/TXQ state, timers, RCU, `synchronize_net()`, and management action frame builders.
- Integration role: coordinates the three-way state machine between mac80211, peer responses, and driver `ampdu_action()` readiness; it also preserves ordering by stopping TXQs and moving pending packets between per-TID and per-queue lists.
- Risks/study notes: heavy state-bit logic (`WANT_START`, `DRV_READY`, `SENT_ADDBA`, `RESPONSE_RECEIVED`, `STOPPING`) is the main audit target; races around timeout expiry vs response arrival vs stop requests are explicitly handled and easy to break.
