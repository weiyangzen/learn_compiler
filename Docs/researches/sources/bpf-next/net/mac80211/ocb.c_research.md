# Research: sources/bpf-next/net/mac80211/ocb.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/ocb.c`
- Purpose: implements OCB mode join/leave and peer-station lifecycle for 802.11p-style operation without association.
- Important symbols:
  - `ieee80211_ocb_join()` configures fixed operating parameters, acquires a shared channel context through `ieee80211_link_use_channel()`, marks the interface joined, schedules housekeeping, and enables carrier.
  - `ieee80211_ocb_rx_no_sta()` creates incomplete peer STA entries on first RX from unknown peers, subject to `IEEE80211_OCB_MAX_STA_ENTRIES`.
  - `ieee80211_ocb_work()` finishes pending STA insertions and runs deferred housekeeping.
  - `ieee80211_ocb_housekeeping()` expires inactive peers using `ieee80211_sta_expire()` and rearms a periodic timer.
  - `ieee80211_ocb_leave()` flushes complete and incomplete STAs, releases carrier/channel state, purges skb queue, and synchronously deletes the housekeeping timer.
- Dependencies/configuration:
  - Uses `rate_control_rate_init()` after moving new peers through AUTH/ASSOC/AUTHORIZED states.
  - Uses `wiphy_work_queue()` as the deferred execution path from RX and timer callbacks into the wiphy-locked worker.
  - Constants define lifetime policy: 60s housekeeping interval, 240s inactivity limit, 128 STA cap.
- Integration role: provides the OCB-specific interface state machine on top of generic mac80211 station, channel-context, workqueue, and timer infrastructure.
- Risks:
  - `ieee80211_ocb_finish_sta()` returns with RCU held by contract; caller immediately does `rcu_read_unlock()`. This is subtle and easy to misuse if refactored.
  - Incomplete-station list handling spans RX, worker, and leave teardown; missed locking or state checks would leak or double-free STAs.
  - STA cap is hard refusal only; no eviction policy exists.
- Study notes:
  - Control flow is simple: unknown peer RX enqueues placeholder STA, worker finalizes insertion, timer periodically expires stale peers.
  - Compare with IBSS peer handling if deeper behavior context is needed, but this file stands on its own for OCB specifics.
