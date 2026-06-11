# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.c

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.c`
- Purpose: dynamic-mechanism engine for runtime tuning: DIG, false-alarm tracking, RSSI monitoring, rate adaptation thresholds, EDCA turbo, TX power tracking, dynamic EDCCA, and CFO/ATC handling.
- Important symbols/configuration:
  - Static tuning tables: `ofdmswing_table`, `cckswing_table_ch1ch13`, `cckswing_table_ch14`, `edca_setting_dl`, `edca_setting_ul`.
  - Init path: `rtl8723be_dm_init()` seeds DIG, RA mask policy, EDCA, dynamic BB power save, dynamic TX power, TX power tracking, and ATC.
  - Watchdog path: `rtl8723be_dm_watchdog()` is the periodic orchestrator gated by RF/power-save state.
  - Key routines: `rtl8723be_dm_dig()`, `rtl8723be_dm_false_alarm_counter_statistics()`, `rtl8723be_dm_check_rssi_monitor()`, `rtl8723be_dm_refresh_rate_adaptive_mask()`, `rtl8723be_dm_check_edca_turbo()`, `rtl8723be_dm_txpower_tracking_callback_thermalmeter()`, `rtl8723be_dm_dynamic_atc_switch()`.
- Dependencies: heavy use of shared rtlwifi helpers (`rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_write_byte`, `rtl_find_sta`, `rtl8723be_fill_h2c_cmd`), DM state in `struct rtl_priv`, BT coexistence hooks, and register constants from `reg.h`/`dm.h`.
- Integration role: this is the main closed-loop runtime adaptation layer. It feeds firmware RSSI reports, updates rate tables through `cfg->ops->update_rate_tbl`, triggers IQK/LCK recalibration through PHY callbacks, and rewrites BB/MAC thresholds.
- Risks:
  - Many thresholds and register values are fixed magic constants with chip-specific assumptions.
  - Several routines rely on shared mutable counters and static locals (`last_txok_cnt`, `last_rxok_cnt`), so behavior is stateful across watchdog invocations.
  - Busy hardware interactions occur under locks or watchdog context; regressions here can destabilize link quality rather than fail fast.
- Study notes: start from `rtl8723be_dm_watchdog()`, then expand each called routine. The TX-power path crosses into `phy.c`; RSSI/RA mask updates cross into `hw.c` H2C rate-mask programming.
