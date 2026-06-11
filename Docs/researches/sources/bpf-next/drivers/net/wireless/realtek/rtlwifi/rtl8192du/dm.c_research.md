# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/dm.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/dm.c`
- Purpose: dynamic-management routines for the USB 8192DU variant, especially DIG, RSSI reporting, false-alarm handling, tx power tracking, and a 1R/2R CCA mode switch.
- Important symbols/config: `rtl92du_dm_init`, `rtl92du_dm_watchdog`, `rtl92du_dm_pwdb_monitor`, and the 5 GHz single-MAC-only `rtl92du_dm_1r_cca` heuristic with thresholds 35/30.
- Dependencies: mostly shared rtl8192d DM/common helpers (`rtl_dm_diginit`, `rtl92d_dm_*`, H2C command helper) plus local state in `rtl_priv`.
- Integration role: watchdog-time RF/baseband adaptation layer invoked after hardware init.
- Risks: the `CCA_1R` path has an “Is this branch reachable?” comment, suggesting uncertainty; watchdog short-circuits on several power-state flags, so debugging “DM not running” requires checking gating state first.
- Study notes: the file is intentionally thin and delegates most adaptive algorithms to shared rtl8192d common code.
