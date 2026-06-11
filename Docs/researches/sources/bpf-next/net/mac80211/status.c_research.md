# Research: sources/bpf-next/net/mac80211/status.c

Source group: `group-004095-e6e40f6cebb1`
Grouped report: `Docs/researches/groups/group-004095-e6e40f6cebb1_research.md`

## `sources/bpf-next/net/mac80211/status.c`
- Purpose: handles TX completion/status processing, including irq-safe queueing, retry/ACK accounting, filtered-frame recovery for sleeping stations, radiotap monitor reporting, ack-cookie completion, and low-ACK loss detection.
- Important symbols/configuration: `ieee80211_tx_status_irqsafe()` defers status handling to tasklet context; `ieee80211_handle_filtered_frame()` is the AP powersave retry/buffer path for frames rejected because the STA slept; `ieee80211_tx_status_ext()` is the main entry point and updates `sta->deflink.status_stats` plus rate control; `__ieee80211_tx_status()` handles non-encap skb-specific bookkeeping, BAR retry logic, and monitor injection; `STA_LOST_PKT_THRESHOLD` / `STA_LOST_PKT_TIME` define packet-loss CQM heuristics.
- Dependencies/integration: depends on `sta_info` lookup/state, rate control callbacks, cfg80211 tx-status reporting, monitor/radiotap formatting, TDLS teardown resend handling, and AP powersave code in `sta_info.c`. Status paths also update airtime AQL pending counters through `ieee80211_sta_update_pending_airtime()`.
- Risks: this is an ordering-sensitive boundary between driver status callbacks and mac80211 software state. The filtered-frame comments document a real race between RX sleep indication and TX status; drivers must preserve ordering assumptions. Status handling also bifurcates on injected vs HW-encapsulated vs normal frames, so stats and skb lifetime rules differ by path.
- Study notes: follow three layers separately: immediate irq-safe enqueue, generic `ieee80211_tx_status_ext()` accounting, and skb-specific cleanup/reporting in `__ieee80211_tx_status()`. The file is also a good place to understand how mac80211 turns TX failures into PS buffering, BAR retries, cfg80211 notifications, and monitor radiotap metadata.
