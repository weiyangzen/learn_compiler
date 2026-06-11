# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/tx.c

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/tx.c`
- Purpose: core TX-path implementation for TI `wlcore` WLAN devices. It selects queued SKBs, assigns firmware TX descriptors/IDs, aggregates packets into `wl->aggr_buf`, pushes them over the device bus, handles TX completion, and manages queue stop/wake and reset/flush behavior.
- Important symbols:
  - Descriptor/ID lifecycle: `wl1271_alloc_tx_id()`, `wl1271_free_tx_id()`, `wl1271_tx_allocate()`, `wl1271_tx_fill_hdr()`, `wl1271_prepare_tx_frame()`.
  - Queue selection/dequeue: `wlcore_select_ac()`, `wlcore_lnk_dequeue*()`, `wlcore_vif_dequeue_high_prio()`, `wl1271_skb_dequeue()`, `wl1271_skb_queue_head()`.
  - TX execution/completion: `wlcore_tx_work_locked()`, `wl1271_tx_work()`, `wlcore_tx_complete()`, `wl1271_tx_complete_packet()`.
  - Recovery/reset/flow control: `wl1271_tx_reset_link_queues()`, `wl12xx_tx_reset_wlvif()`, `wl12xx_tx_reset()`, `wl1271_tx_flush()`, `wl1271_handle_tx_low_watermark()`, `wlcore_stop_queue*()`, `wlcore_wake_queue*()`.
  - AP-specific behavior: `wl1271_tx_ap_update_inconnection_sta()`, `wl1271_tx_regulate_link()`, HLID selection in `wl12xx_tx_get_hlid*()`.
- Dependencies:
  - Heavy use of `struct wl1271` / `struct wl12xx_vif` state from `wlcore.h` and `wlcore_i.h`.
  - Bus/hardware abstractions come through `wlcore_hw_*`/`wlcore_*` ops, e.g. `wlcore_hw_calc_tx_blocks()`, `wlcore_write_data()`, `wlcore_write32()`.
  - mac80211 integration via `ieee80211_*` helpers, `IEEE80211_SKB_CB`, queue stop/wake, TX status reporting, delayed work, and frame parsing helpers.
  - Power management via `pm_runtime_resume_and_get()` / `pm_runtime_put_autosuspend()`.
- Integration role:
  - Bridges mac80211 software queues and firmware-owned TX memory/descriptor rings.
  - Encodes firmware TX header fields such as lifetime, session counter, rate policy, dummy/EAPOL/host-encrypt flags.
  - Uses hardware quirks to decide packet alignment, padding, session handling, and end-of-transaction notification.
  - AP mode uses per-link HLIDs and per-link queues; STA/P2P paths mostly use single device/AP HLIDs.
- Risks:
  - Queue accounting is split across `wl->tx_queue_count`, `wlvif->tx_queue_count`, `wl->tx_allocated_pkts[]`, `wl->links[hlid].allocated_pkts`; mismatches would stall or overrun queues.
  - Locking is subtle: comments require `wl->mutex` for some call paths, while queue counters use `wl_lock`; reset/flush paths also manipulate the same structures.
  - TX completion rewrites SKB layout (`skb_pull`, TKIP header restoration); any mismatch with prepare path would corrupt frames returned to mac80211.
  - `wl1271_prepare_tx_frame()` deliberately suppresses many error propagations from higher layers; operational failures may degrade silently except for warnings/recovery scheduling.
  - Dummy-packet special casing is pervasive and easy to mishandle.
- Study notes:
  - Read this as a pipeline: dequeue -> allocate descriptor/blocks -> fill header -> aggregate -> bus write -> firmware interrupt -> completion -> restore SKB/status.
  - The fairness logic is two-level round robin: first access category, then vif, then link, with hardware-specific high/low priority screening.
  - `active_hlids` is only populated for “data present” frames and then fed into RX-streaming rearm, so TX activity influences RX behavior.
