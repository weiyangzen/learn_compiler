# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mac.c

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mac.c`
- Purpose: generic mac80211-facing control layer for rt2x00 devices. It translates mac80211 callbacks into rt2x00 queue, radio, interface, crypto, antenna, scan, and beacon operations.
- Important symbols: `rt2x00mac_tx_rts_cts()` synthesizes software RTS/CTS-to-self frames when hardware lacks `set_rts_threshold()`. `rt2x00mac_tx()` selects queues, enforces presence/state checks, handles ATIM routing, and writes frames through `rt2x00queue_write_tx_frame()`. The rest of the file is the callback surface for start/stop, interface add/remove, config/filter, TIM updates, key programming, BSS changes, queue params, rfkill, flush, and antenna state.
- Dependencies: heavily coupled to mac80211 types/APIs (`ieee80211_hw`, `ieee80211_vif`, TX flags/rates, beacon helpers, workqueue helpers) and rt2x00 core helpers (`rt2x00lib_*`, `rt2x00queue_*`, crypto helpers, capability flags, device state bits).
- Integration role: this is the reusable MAC shim that device-specific drivers like `rt61pci` register in their `ieee80211_ops`. It centralizes policy that would otherwise be duplicated across PCI/USB chip drivers.
- Risks: many paths silently free TX SKBs on state/queue failures, so correctness depends on queue backpressure and accurate `DEVICE_STATE_*` bits. Beacon/interface counters (`intf_ap_count`, `intf_sta_count`, `intf_beaconing`, `intf_associated`) are manually maintained and must stay consistent with callback ordering. Hardware crypto support is intentionally limited: MFP, IBSS group keys, and USB TKIP are rejected. Antenna handling uses `3` as diversity sentinel and maps it differently for software vs hardware diversity.
- Study notes: `bss_info_changed()` is the highest-value function to trace for runtime behavior because it ties association, beaconing, BSSID changes, and ERP reconfiguration together. `set_tim()` only marks beacon updates and queues `intf_work`; actual beacon rewriting happens elsewhere.
