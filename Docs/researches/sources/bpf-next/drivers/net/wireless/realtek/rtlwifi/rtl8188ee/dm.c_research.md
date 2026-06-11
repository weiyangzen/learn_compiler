# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.c

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.c`
- Purpose: runtime “dynamic mechanism” logic for RTL8188EE: DIG/initial gain control, false-alarm accounting, CCK packet-detect thresholding, dynamic TX power, thermal-based TX power tracking, EDCA turbo, rate-mask refresh, RSSI/PWDB monitoring, and antenna diversity/training.
- Important symbols/configuration: `ofdmswing_table`, `cck_tbl_ch1_13`, `cck_tbl_ch14`, `CAL_SWING_OFF`, `rtl88e_set_iqk_matrix()`, `rtl88e_dm_dig()`, `dm_txpower_track_cb_therm()`, `rtl88e_dm_watchdog()`. State lives mostly in `rtlpriv->dm`, `rtlpriv->dm_digtable`, `rtlpriv->falsealm_cnt`, `rtlpriv->phy`, and antenna state in `fat_table`.
- Dependencies: extensive BB/RF register access through `rtl_set_bbreg`, `rtl_get_bbreg`, `rtl_set_rfreg`, `rtl_write_byte/dword`; calibration and TX power helpers from `phy.c`; station lookup/rate table update through core ops; timer callback integration for fast antenna training.
- Integration role: this file is the periodic adaptation engine. `rtl88e_dm_init()` seeds DM state during hardware init, and `rtl88e_dm_watchdog()` is the regular control loop gated on RF/firmware power state.
- Risks: many hard-coded thresholds/register addresses; several static counters make behavior stateful across invocations. There are visible bug risks: `rtl88e_dm_txpower_track_adjust()` computes `ofdm_base - ofdm_val` even in the “increase” branch, which can underflow in `u8`; `dm_txpower_track_cb_therm()` bounds `ofdm_index` using `rtldm->ofdm_index[i] < ofdm_min_index` instead of the newly computed `ofdm_index[i]`; `rtl88e_dm_pwdb_monitor()` updates `last_record_*` with deltas rather than totals, which makes later delta calculations suspect.
- Study notes: read this as a collection of independent feedback loops tied together by `rtl88e_dm_watchdog()`. The most important flows are false-alarm stats -> DIG/CCK threshold, thermal meter -> TX swing recalibration/IQK/LCK, and per-peer RSSI stats -> antenna choice / rate adaptation.
