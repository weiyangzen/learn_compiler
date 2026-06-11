# Research: sources/bpf-next/net/mac80211/scan.c

Source group: `group-004094-15787e03525f`
Grouped report: `Docs/researches/groups/group-004094-15787e03525f_research.md`

## `sources/bpf-next/net/mac80211/scan.c`
- Purpose: mac80211 scanning implementation for BSS discovery and scan orchestration, covering RX-side beacon/probe processing, software scan state machine, hardware scan preparation/completion, IBSS scan, and scheduled scan start/stop.
- Important symbols/configuration: timing constants `IEEE80211_PROBE_DELAY`, `IEEE80211_CHANNEL_TIME`, `IEEE80211_PASSIVE_CHANNEL_TIME`. RX ingestion is `ieee80211_scan_rx()` plus `ieee80211_bss_info_update()`/`ieee80211_inform_bss()`. Active scan state machine lives in `ieee80211_scan_work()` with states such as `SCAN_DECISION`, `SCAN_SET_CHANNEL`, `SCAN_SEND_PROBE`, `SCAN_SUSPEND`, `SCAN_RESUME`. Public control points include `ieee80211_request_scan()`, `ieee80211_scan_cancel()`, `ieee80211_request_sched_scan_start()`, and `ieee80211_request_sched_scan_stop()`.
- Dependencies: cfg80211 BSS APIs, channel definitions, sched-scan interfaces, probe-request builders, driver ops (`drv_hw_scan`, `drv_sw_scan_start`, `drv_cancel_hw_scan`, `drv_sched_scan_start/stop`), random MAC/SN helpers, and mesh/mac80211 internal scan bookkeeping.
- Integration role: RX path in `rx.c` calls `ieee80211_scan_rx()` for beacons/probe responses before normal per-interface handling. This file then decides whether the frame is relevant to current scan contexts, updates cfg80211 BSS entries, and drives scan lifecycles across software/hardware/offchannel modes.
- Risks: scan state is distributed across RCU pointers, bitfields in `local->scanning`, delayed work, and driver callbacks. Cancellation/completion races are explicitly handled, especially for hardware scans across bands; regressions here can leak `scan_req`, double-complete cfg80211 requests, or leave scan bits inconsistent. Address filtering for probe responses is also subtle with random MACs, 6 GHz broadcast acceptance, and MLO link addresses.
- Study notes: understand scanning in two slices: RX-side BSS learning and TX/workqueue-driven channel traversal. The on-channel fast case inside `__ieee80211_start_scan()` is a special path worth separating mentally from normal offchannel software scan and from hardware scan fallback.
