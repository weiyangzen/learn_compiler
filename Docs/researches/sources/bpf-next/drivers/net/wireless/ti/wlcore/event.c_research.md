# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/event.c

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/event.c`
- Purpose: handles firmware-originated events and translates them into driver/mac80211 actions.
- Core mailbox path: `wl1271_event_handle()` reads the selected mailbox buffer via `wlcore_read()`, delegates event decoding to `wl->ops->process_mailbox_events()`, then ACKs through `wl->ops->ack_event()`. `wl1271_event_unmask()` programs the firmware event mask via ACX.
- Important event handlers: fw logger extraction from an SDIO ring buffer, RSSI trigger notifications, BA RX constraint updates, channel-switch completion, dummy TX packet handling, max-TX-failure/inactive-sta disconnect reporting, ROC completion, and beacon-loss handling with delayed connection-loss work.
- Dependencies: strongly tied to mac80211 notification APIs (`ieee80211_cqm_rssi_notify`, `ieee80211_sched_scan_stopped`, `ieee80211_chswitch_done`, `ieee80211_csa_finish`, `ieee80211_report_low_ack`, `ieee80211_ready_on_channel`, `ieee80211_connection_loss`) and to per-chip ops for mailbox processing.
- Integration role: command paths in `cmd.c` sometimes wait for event completion (`remove_peer`, DFS config), and init code unmasks events based on STA/AP mode. This file is the asynchronous counterpart to the synchronous command layer.
- Risks: firmware logger logic assumes specific WL18xx buffer layout/addresses and validates only some bounds; event handling mutates vif/link flags and workqueues, so ordering with role teardown/recovery is delicate; some behaviors intentionally tolerate firmware bugs.
- Study notes: pair this file with `event.h` enums and with any chip-specific mailbox decoder to understand which raw bits eventually call these handlers.
