# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.c`
Purpose: PHY/baseband/RF control layer, including BB/MAC table loading, bandwidth/channel switching, tx-power handling, IQK/LC calibration, scan-time DIG adjustments, and RF power-state transitions.

Important symbols/configuration:
- `rtl8723e_phy_query_rf_reg` / `rtl8723e_phy_set_rf_reg`: synchronized RF register access; can route to direct serial access or deprecated FW path.
- `rtl8723e_phy_mac_config`, `rtl8723e_phy_bb_config`, `rtl8723e_phy_rf_config`: load initialization tables and set core analog/BB/RF state.
- `_rtl8723e_phy_config_*_with_headerfile`: replay generated arrays from `table.c`.
- `store_pwrindex_diffrate_offset` and `_rtl8723e_phy_config_bb_with_pgheaderfile`: capture per-rate tx-power offsets into `rtlphy->mcs_txpwrlevel_origoffset`.
- `rtl8723e_phy_set_txpower_level`, `rtl8723e_phy_update_txpower_dbm`: compute/apply current tx power using efuse-derived tables.
- `rtl8723e_phy_set_bw_mode_callback`, `rtl8723e_phy_sw_chnl_callback`, `_rtl8723e_phy_sw_chnl_step_by_step`: bandwidth/channel reconfiguration state machines.
- `_rtl8723e_phy_iq_calibrate`, `rtl8723e_phy_iq_calibrate`, `_rtl8723e_phy_lc_calibrate`: RF calibration logic and result selection.
- `_rtl8723e_phy_set_rf_power_state` / `rtl8723e_phy_set_rf_power_state`: ERFON/ERFOFF/ERFSLEEP transitions, including NIC disable path and TX-queue drain wait.

Dependencies:
- Shared rtl8723 common helpers for RF serial access, BB access, calibration register save/restore, tx-power conversions, command-array helpers.
- Static config arrays from `table.h`.
- Power-state interaction with PCI tx rings and rtlwifi power-save state.

Integration role:
- Called during hardware init from `hw.c`, during scan/channel changes from `sw.c` hal ops, and during power transitions.
- Bridges static PHY tables plus runtime dynamic management.

Risks:
- Many timing-sensitive delays (`udelay`, `mdelay`) and magic calibration constants.
- Table replay code treats sentinel values (`0xfe`..`0xf9`) as delay markers inline with register/value arrays.
- `rtl8723e_phy_set_bw_mode` ignores `ch_type` and only uses preexisting `rtlphy->current_chan_bw`; caller must set state elsewhere.
- IQK/LC code is fragile and hardware-version-sensitive.
- The FW RF write path is stubbed as deprecated warning only.

Study notes:
- Start with config loaders, then tx-power functions, then channel/bandwidth switching, then calibration.
- Pay attention to how `rtlphy` caches state (`rfreg_chnlval`, `current_chan_bw`, `mcs_txpwrlevel_origoffset`, backups).
