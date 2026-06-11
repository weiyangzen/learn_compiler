# Research: sources/bpf-next/net/mac80211/main.c

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/main.c`
- Purpose: core mac80211 subsystem setup and teardown. It configures hardware defaults, validates driver capabilities, registers the wiphy, owns restart/reconfig/filter logic, and provides common notification helpers for BSS/link changes.
- Important symbols: `ieee80211_configure_filter()` computes RX filter flags and multicast programming; `ieee80211_calc_hw_conf_chan()` and `ieee80211_hw_config()` manage channel/power/SMPS and driver reconfig; `ieee80211_bss_info_change_notify()`, `ieee80211_vif_cfg_change_notify()`, and `ieee80211_link_info_change_notify()` are the main driver notification frontends; `ieee80211_alloc_hw_nm()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, and `ieee80211_free_hw()` define subsystem lifetime.
- Dependencies/integration: interfaces with nearly every mac80211 subsystem: interface creation/removal from `iface.c`, mesh init/stop, WEP/rate-control setup, LED init/exit, TXQ flow setup, restart/reconfig work, and driver ops validation.
- Configuration logic: `ieee80211_register_hw()` mutates `wiphy` capabilities based on ops/hw flags, synthesizes monitor/AP_VLAN support, derives scan IE budgets from advertised PHY capabilities, and enforces many MLO-era invariants. The default management subtype table and HT/VHT capability masks are defined here.
- Risks: driver capability mismatches are rejected early, especially around channel contexts, MLO, scan support, queues, crypto, and NAN. Restart flow is delicate: it flushes work, cancels scans/ROC, synchronizes RX/TX, then calls `ieee80211_reconfig()`. Filter configuration uses a sentinel high bit contract with drivers.
- Study notes: this file is the best entry point for understanding what mac80211 expects from a driver and which features are implemented in software vs. delegated.
