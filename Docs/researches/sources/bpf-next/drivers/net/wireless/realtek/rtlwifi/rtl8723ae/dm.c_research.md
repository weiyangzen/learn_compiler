# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.c`
Purpose: dynamic-mechanism controller for RTL8723AE: DIG, false-alarm accounting, dynamic TX power, EDCA tuning, RF-saving, rate adaptation refresh, and BT coexist watchdog hooks.

Important symbols/configuration:
- DIG path: `rtl8723e_dm_false_alarm_counter_statistics()`, `rtl92c_dm_ctrl_initgain_by_fa()`, `rtl92c_dm_ctrl_initgain_by_rssi()`, `rtl8723e_dm_write_dig()`.
- CCK packet-detect threshold switching uses `RCCK0_CCA` and `RCCK0_SYSTEM`.
- Dynamic TX power uses `TX_POWER_NEAR_FIELD_THRESH_*` and calls `rtl8723e_phy_set_txpower_level()` when level changes.
- EDCA turbo rewrites `REG_EDCA_BE_PARAM` based on uni-cast TX/RX balance and BT-provided EDCA overrides.
- RF/baseband power saving manipulates `RFPGA0_XCD_*`, `ROFDM0_AGCPARAMETER1`, and raw BB addresses.
- `rtl8723e_dm_watchdog()` is the top-level periodic entry, gated by RF power state and firmware LPS state.

Dependencies:
- Uses rtlwifi common DM helpers from `../rtl8723com/dm_common.h`.
- Calls PHY, HW-reg, BT coexist, and MAC state helpers.
- Consumes thresholds/macros from `dm.h` and register names from `reg.h`.

Integration role: periodic runtime adaptation layer between observed link conditions and hardware tuning.

Risks:
- Many heuristics are static thresholds and magic values; behavior changes can be nonlinear.
- Several functions are stubs or no-ops (`rtl8723e_dm_pwdb_monitor`, `rtl8723e_dm_check_txpower_tracking`), indicating incomplete feature paths.
- Static locals (`binitialized`, cached register snapshots) make behavior stateful across calls and harder to reason about.
- Raw register writes to unnamed addresses (`0xa74`, `0x818`) reduce maintainability.

Study notes: start from `rtl8723e_dm_watchdog()` and follow the call tree; that reveals which mechanisms are truly active.
