# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.c

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.c`
- Purpose: shared dynamic-management engine: DIG/false-alarm control, EDCA turbo, dynamic TX power, thermal tracking, RF saving, BT coexistence policy, and watchdog orchestration.
- Important symbols: swing tables (`ofdmswing_table`, `cckswing_table_*`), `rtl92c_dm_watchdog`, `rtl92c_dm_write_dig`, `rtl92c_dm_dynamic_txpower`, `rtl92c_dm_check_txpower_tracking`, `rtl92c_dm_bt_coexist`, and helper routines for false-alarm stats and power tracking.
- Dependencies/integration: depends on shared PHY helpers (`rtl92c_phy_*`), low-level BB/RF access, `rtl_priv` DM/BT/PS state, and `reg.h` register definitions from the 8192CE family. This is a periodic control loop used by higher HAL code.
- Risks/study notes: many thresholds are magic constants derived from vendor tuning. Several functions use `static` locals (`initialized`, `last_txok_cnt`, `media_connect`) that are shared across devices, which is risky in multi-device scenarios. `txpwr_level[]` in the thermal callback is declared but never populated before influencing compensation branches, so that path deserves scrutiny.
