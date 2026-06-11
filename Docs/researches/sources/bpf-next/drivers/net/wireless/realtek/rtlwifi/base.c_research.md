# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/base.c

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/base.c`
- Purpose: large shared runtime layer for `rtlwifi`, handling mac80211 capability setup, TX metadata preparation, AMPDU state, deferred work, watchdogs, C2H processing, scan bookkeeping, and several management-frame helpers.
- Important symbols: `_rtl_init_mac80211`, `_rtl_init_hw_ht_capab`, `_rtl_init_hw_vht_capab`, `rtl_init_core`, `rtl_get_tcb_desc`, `rtlwifi_rate_mapping`, `rtl_tx_report_handler`, `rtl_watchdog_wq_callback`, `rtl_c2hcmd_enqueue`, `rtl_send_smps_action`, `rtl_make_del_ba`, `rtl_recognize_peer`.
- Dependencies: uses `wifi.h`, `rc.h`, `efuse.h`, `cam.h`, `ps.h`, `regd.h`, `pci.h`, plus Linux/mac80211 networking types. It depends heavily on `rtlpriv->cfg->ops` and optional BT coexistence callbacks.
- Integration role: this is the shared policy/mechanics layer between mac80211 and chip-specific `rtlwifi` ops. It sets supported bands/caps, translates mac80211 rate/protection decisions into driver descriptors, and runs periodic maintenance via workqueues.
- Notable behavior: watchdog computes traffic/load windows, manages power-save entry/exit, triggers roaming on beacon loss, expires scan-list entries, and runs coexistence callbacks. TX report handling tracks special packets by software sequence numbers and uses C2H firmware events for ACK status.
- Risks: many hard-coded heuristics and timeouts (traffic thresholds, 3-second TX report timeout treated as ACK, 10-second roam loss), manual 802.11/IP/UDP frame parsing, and vendor recognition via OUIs/BSSID prefixes can misclassify peers.
- Study notes: read in this order: mac80211 init, `rtl_get_tcb_desc` TX path, AMPDU helpers, watchdog/C2H queueing, then the management/action-frame helpers and peer-recognition heuristics.
