# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.c`
Purpose: shared dynamic-management logic for RTL8192D: thermal TX power tracking, false-alarm accounting, DIG/CCK packet-detect tuning, EDCA turbo, and RSSI-based state updates.

Important symbols/configuration: `ofdmswing_table`, `cckswing_table_*`, and thermal `index_mapping*` tables drive register-programmed power swing. Core flows are `rtl92d_dm_txpower_tracking_callback_thermalmeter()`, `rtl92d_dm_false_alarm_counter_statistics()`, `rtl92d_dm_dig()`, and `rtl92d_dm_check_edca_turbo()`. State is carried in `rtlpriv->dm`, `dm_digtable`, `falsealm_cnt`, `rtlphy->iqk_matrix`, and efuse calibration fields.

Dependencies/integration: heavily depends on BB/RF register helpers (`rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, `rtl_set_rfreg`), PHY calibration callbacks in `rtlpriv->cfg->ops`, and locking helpers from `phy_common.h` for CCK/PageA access. `rtl8192de/dm.c` invokes these routines from its watchdog path.

Risks/study notes: behavior is table-driven and hardware-specific; most limits are implicit. `rtl92d_dm_rxgain_tracking_thermalmeter()` indexes `index_mapping` from a raw thermal delta without an explicit clamp. `cck_index` starts at `0` in the active adjustment path rather than from `cck_index_old`, so 2.4 GHz CCK adjustments are worth re-checking if behavior looks odd.
