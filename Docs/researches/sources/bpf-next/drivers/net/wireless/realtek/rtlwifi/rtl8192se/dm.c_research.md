# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/dm.c

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/dm.c`
- Purpose: dynamic management loop for EDCA turbo, tx-power tracking, rate adaptation, DIG/initial gain, false-alarm accounting, MRC switching, and dynamic TX power.
- Important symbols/configuration: `_rtl92s_dm_check_edca_turbo()`, `_rtl92s_dm_refresh_rateadaptive_mask()`, `_rtl92s_dm_switch_baseband_mrc()`, `_rtl92s_dm_dynamic_txpower()`, DIG initialization and watchdog path `rtl92s_dm_watchdog()`.
- Dependencies: register I/O, PHY/FW command helpers, firmware-version checks, statistics in `rtlpriv->stats`, and many fields under `rtlpriv->dm`/`ra`.
- Integration role: periodic policy layer that adjusts hardware/runtime settings after basic init.
- Risks: many thresholds are magic constants and branch on RF type/firmware version; some logic is visibly coarse or duplicated, e.g. `_rtl92s_dm_init_rate_adaptive_mask()` computes `useramask` then immediately forces it to `false`, which effectively disables that feature in this file.
- Study notes: start with `rtl92s_dm_init()` and `rtl92s_dm_watchdog()`; the rest are pluggable sub-policies keyed off shared state in `rtl_priv`.
