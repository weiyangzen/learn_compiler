# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.c`
- Purpose: RTL8192EE dynamic-management logic: false-alarm accounting, DIG, CCK CCA thresholding, RSSI monitoring, EDCA turbo, rate adaptation mask refresh, primary CCA handling, adaptivity/EDCCA, ATC/crystal tracking, and the watchdog loop that runs them.
- Important symbols/config: key routines are `rtl92ee_dm_false_alarm_counter_statistics()`, `rtl92ee_dm_dig()`, `rtl92ee_dm_check_rssi_monitor()`, `rtl92ee_dm_check_edca_turbo()`, `rtl92ee_dm_dynamic_primary_cca_check()`, `rtl92ee_dm_dynamic_atc_switch()`, `rtl92ee_dm_init()`, and `rtl92ee_dm_watchdog()`.
- Dependencies: BB/MAC register helpers, `dm.h` thresholds/register names, firmware H2C helper `rtl92ee_fill_h2c_cmd()`, entry-list iteration, and generic rate-table update hooks from `cfg->ops`.
- Integration role: policy layer that continuously retunes radio behavior after initialization; `rtl92ee_dm_watchdog()` is the periodic entry point.
- Risks: behavior is heuristic-heavy and threshold-driven, with many magic cutoffs. Several functions keep `static` local state (`last_txok_cnt`, `last_rxok_cnt`, `count_down`), which is shared across all devices using this module, not per-device. That is a real multi-device coupling risk.
- Study notes: the watchdog path is the best map: gather counters -> RSSI -> DIG/adaptivity/CCA -> rate mask -> EDCA -> ATC -> primary CCA. Read `dm.h` alongside this file for threshold meaning.
