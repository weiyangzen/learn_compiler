# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/txrx.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/txrx.c`
Purpose: core CW1200 datapath implementation, covering TX preparation, TX policy caching/upload, RX decode, TX confirmations, key bookkeeping, and AP link-ID lifecycle.

Important symbols/configuration: `tx_policy_build/find/get/put/upload` translate mac80211 retry tables into firmware retry-policy slots; `cw1200_tx()` runs the TX pipeline (`calc_link_ids`, PM/TID/crypto/alignment/action checks, WSM header build, BT priority, rate policy, queueing); `cw1200_rx_cb()` decodes `wsm_rx`, strips crypto/TSF metadata, handles PS-Poll, beacons, action frames, and early AP-mode RX buffering; link-ID helpers (`cw1200_find_link_id`, `cw1200_alloc_link_id`, `cw1200_link_id_gc_work`) maintain AP peer mapping and garbage collection.

Dependencies: heavy coupling to mac80211 (`ieee80211_*`, tx/rx status, STA buffering), CW1200 queue/BH/workqueue infrastructure, firmware WSM API (`wsm_set_tx_rate_retry_policy`, `wsm_reset`, `wsm_map_link`), Linux locking primitives, and debug helpers.

Integration role: this is the boundary between mac80211 packets and firmware transport. It converts host-side policy/state into firmware-friendly headers, queue entries, retry tables, and link IDs, then reverses the process on RX and TX-confirm paths.

Risks: many firmware-specific workarounds and magic behaviors are embedded here (rate-policy injection, requeue handling, action-frame filtering, listen-interval rewrite); correctness depends on careful lock ordering between TX queues, `ps_state_lock`, and `tx_policy_cache.lock`; malformed skb headroom/alignment causes hard drops; AP link-ID reclamation is stateful and timing-dependent; some `BUG_ON`/`WARN_ON` paths assume queue/accounting invariants hold.

Study notes: trace `cw1200_tx()` with `struct cw1200_txpriv`, then follow `wsm_get_tx()`/`cw1200_tx_confirm_cb()` to see full lifetime of one frame; separately study `cw1200_rx_cb()` for firmware-to-mac80211 metadata conversion and AP power-save behavior.
