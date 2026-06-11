# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.c

Source group: `group-002876-084c6f60f2c7`
Grouped report: `Docs/researches/groups/group-002876-084c6f60f2c7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.c`
This is the runtime “dynamic mechanism” engine for RTL8821AE/RTL8812AE: gain control, RSSI tracking, EDCA tuning, thermal/power compensation, CFO/ATC correction, IQ calibration, and a small 8812/8821 split for 2-stream vs 1-stream hardware. `rtl8821ae_dm_init()` seeds the state, and `rtl8821ae_dm_watchdog()` is the periodic orchestrator gated by RF/power-save state.

Important symbols/configuration:
- `txscaling_tbl` / `rtl8821ae_txscaling_table`: 37-entry BB swing tables indexed in 0.5 dB steps.
- `edca_setting_dl[]` / `edca_setting_ul[]`: peer-vendor-specific EDCA presets.
- Many `*_delta_swing_table_idx_*` arrays: temperature delta to power-index compensation tables, split by chip, band, path, and whether rate is CCK.
- `rtl8821ae_dm_txpower_track_adjust()`, `rtl8821ae_dm_clear_txpower_tracking_state()`, `rtl8821ae_dm_initialize_txpower_tracking_thermalmeter()`: establish and maintain thermal tracking baselines.
- `rtl8821ae_dm_dig()`: computes IGI from link state, RSSI floor, and false alarms.
- `rtl8821ae_dm_check_rssi_monitor()`: pushes RSSI/STBC context to firmware via `rtl8821ae_fill_h2c_cmd()`.
- `rtl8812ae_dm_txpower_tracking_callback_thermalmeter()` and `rtl8821ae_dm_txpower_tracking_callback_thermalmeter()`: the main compensation loops for 8812 and 8821 respectively.
- `rtl8821ae_hw_rate_to_mrate()`: descriptor-rate to management-rate translation used by tx-power logic.

Dependencies:
- Shared rtlwifi state containers (`rtl_priv`, `rtl_dm`, `rtl_hal`, `rtl_phy`, `rtl_mac`, `rtl_efuse`) and common register helpers from included core/base/phy headers.
- Firmware command path in `fw.c` for H2C RSSI reporting.
- PHY calibration/power helpers such as `rtl8821ae_phy_lc_calibrate()`, `rtl8821ae_phy_iq_calibrate()`, `rtl8821ae_phy_set_txpower_level_by_path()`, `rtl8812ae_do_iqk()`.

Integration role:
- Connects live PHY statistics and MAC link state to hardware register programming.
- Bridges firmware rate/C2H feedback into tx-power tracking via `rtl8821ae_dm_update_init_rate()`.
- Contains both chip variants in one file, with frequent `hw_type` branching.

Risks:
- Highly stateful code with many cached baselines; wrong initialization or missed reset would skew later compensation.
- Thermal tracking logic mixes signed and unsigned values (`s8 final_ofdm_swing_index`, index bounds, remnant offsets); off-by-one/boundary mistakes are easy here.
- 8812 and 8821 paths are similar but not identical; copy/paste drift is visible and raises regression risk when changing shared logic.
- `rtl8821ae_dm_watchdog()` serializes many controls behind one lock and power-state gate, so subtle ordering changes could affect behavior.

Study notes:
- Read this as a state machine around `rtlpriv->dm` and `rtlpriv->dm_digtable`, not as isolated helpers.
- Follow `rtl8821ae_dm_watchdog()` first, then drill into DIG, thermal tracking, and EDCA.
- The file is hardware-policy heavy: most “constants” are effectively tuning tables rather than generic algorithms.
