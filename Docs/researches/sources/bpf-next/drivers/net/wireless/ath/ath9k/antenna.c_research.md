# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/antenna.c

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/antenna.c`
- Purpose: antenna diversity / antenna-combining decision logic for selected ath9k chip families, especially AR9285 and later derivatives with EEPROM-programmed diversity controls.
- Important symbols: decision helpers `ath_is_alt_ant_ratio_better()`, `ath_ant_div_comb_alt_check()`, `ath_lnaconf_alt_good_scan()`, `ath_ant_set_alt_ratio()`, `ath_ant_try_scan()`, `ath_ant_try_switch()`, `ath_ant_short_scan_check()`, and the main runtime entry `ath_ant_comb_scan()`.
- Behavior: accumulates packet counts and RSSI from main/alt chains, estimates whether the alternate LNA path or combined modes are better, performs “quick scans” through LNA configurations, and programs updated diversity/fast-div-bias settings via `ath9k_hw_antdiv_comb_conf_set()`.
- Dependencies/integration: depends on `struct ath_ant_comb`, `struct ath_hw_antcomb_conf`, receive status fields (`rs_rssi_ctl[]`, `rs_moreaggr`), debug/stat macros, jiffies/timers, and hardware accessor functions defined elsewhere in ath9k.
- Risks: heuristic-heavy code with many chipset-specific magic thresholds and state-machine branches. Correctness depends on RSSI semantics, packet count windows, and LNA config encodings matching hardware expectations. Mis-tuning here can degrade receive quality in subtle ways.
- Study notes: the long header comment is important; it explains how EEPROM bits map to hardware diversity settings. For code reading, first understand the LNA mode encodings, then follow `ath_ant_comb_scan()` as the orchestrator.
