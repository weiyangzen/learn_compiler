# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.c

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.c`
- Purpose: PHY/RF control plane: MAC/BB/RF table programming, TX-power derivation, channel/bandwidth switching, scan-time IO overrides, IQK/LCK calibration, and RF power-state transitions.
- Important symbols/configuration:
  - Register accessors: `rtl8723be_phy_query_rf_reg()`, `rtl8723be_phy_set_rf_reg()`.
  - Bring-up loaders: `rtl8723be_phy_mac_config()`, `rtl8723be_phy_bb_config()`, `rtl8723be_phy_rf_config()`, plus the header-table walkers `_rtl8723be_phy_config_*`.
  - TX power: `_rtl8723be_store_tx_power_by_rate()`, `phy_txpower_by_rate_config()`, `_rtl8723be_get_txpower_index()`, `rtl8723be_phy_set_txpower_level()`.
  - Channel/bandwidth: `rtl8723be_phy_set_bw_mode[_callback]()`, `rtl8723be_phy_sw_chnl[_callback]()`, `_rtl8723be_phy_sw_chnl_step_by_step()`.
  - Calibration: `rtl8723be_phy_iq_calibrate()`, `_rtl8723be_phy_iq_calibrate()`, path-A/B IQK helpers, `rtl8723be_phy_lc_calibrate()`.
  - RF power state: `rtl8723be_phy_set_rf_power_state()`.
- Dependencies: `def.h` rate enums, BB/RF register names from `reg.h`, table arrays from `table.h`, shared `rtl8723com` helper routines, and mutable state in `struct rtl_phy`, `struct rtl_efuse`, and `struct rtl_priv`.
- Integration role: this module translates EEPROM power data, static configuration arrays, and runtime DM requests into concrete BB/RF register writes. DM and HW both depend on it heavily.
- Risks:
  - Very register- and sequence-sensitive; most helpers assume exact silicon behavior and timing.
  - Calibration code uses repeated “magic” register programs and heuristic result comparison; failures are logged but not deeply diagnosed.
  - The config-table parser supports conditional blocks encoded in arrays; debugging requires understanding both array data and `_rtl8723be_check_positive()`.
  - RF power-state transitions wait on outstanding TX queues and mix MAC/BB/RF state, so race handling matters.
- Study notes: divide study into four lanes: table loading, TX-power computation, channel/bandwidth switching, and calibration. Those are mostly separable.
