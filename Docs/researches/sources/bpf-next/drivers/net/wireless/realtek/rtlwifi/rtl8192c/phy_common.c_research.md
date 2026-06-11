# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.c`
- Purpose: shared RTL8192C PHY/RF support used by chip-specific drivers, covering BB/RF register access, TX power computation, channel/bandwidth switching, IQ/LC/AP calibration entry points, RF path switching, scan-time IO state changes, and RF sleep/on helpers.
- Important symbols: `rtl92c_phy_query_bb_reg`/`rtl92c_phy_set_bb_reg` implement masked BB read/write; `_rtl92c_phy_rf_serial_read`/`_rtl92c_phy_rf_serial_write` drive 3-wire RF access; `_rtl92c_phy_bb8192c_config_parafile` loads PHY/AGC tables through cfg ops; `rtl92c_phy_set_txpower_level`, `rtl92c_phy_update_txpower_dbm`, `_rtl92c_phy_{dbm_to_txpwr_idx,txpwr_idx_to_dbm}` manage channel power state; `rtl92c_phy_set_bw_mode`, `rtl92c_phy_sw_chnl`, `_rtl92c_phy_sw_chnl_step_by_step` coordinate bandwidth/channel changes; `rtl92c_phy_iq_calibrate` is the large IQK orchestration entry.
- Dependencies: heavily depends on `struct rtl_priv/rtl_phy/rtl_efuse/rtl_hal`, chip cfg ops (`phy_rf6052_config`, `config_bb_with_headerfile`, `phy_set_bw_mode_callback`, `phy_lc_calibrate`), register constants from `reg.h`, and generic helpers/macros such as `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_set_rfreg`, `calculate_bit_shift`, `IS_92C_SERIAL`.
- Integration role: this is the reusable “common PHY layer” that rtl8192ce wires into its `rtl_hal_ops`; many functions are `EXPORT_SYMBOL`, so other rtlwifi 8192c-family modules can reuse them.
- Risks: deprecated firmware RF accessors always warn and return no data; `RT_CANNOT_IO(hw)` is compiled as `false` in headers, so “cannot IO” guards are effectively dead in this subset; `rtl8192_phy_check_is_legal_rfpath()` always returns true; AP calibration body is empty; IQK/channel-switch code is timing- and register-sequence-sensitive and packed with magic addresses.
- Study notes: follow call flow from chip init in `rtl8192ce/hw.c` into `rtl92c_phy_{mac,bb,rf}_config`, then into power/channel functions; the `phyreg_def[]` initialization is key for understanding RF path abstraction.
