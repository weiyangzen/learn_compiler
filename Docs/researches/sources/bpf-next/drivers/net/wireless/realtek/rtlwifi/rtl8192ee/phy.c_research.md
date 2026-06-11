# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/phy.c

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/phy.c`
- Purpose: baseband/RF control layer. It implements BB/RF register accessors, MAC/BB/RF table loading from compiled arrays, tx-power derivation, bandwidth/channel switching, scan-time DM pause/resume, IQK/LC calibration, antenna/RF-path switching, and RF power-state transitions.
- Important symbols: low-level accessors `rtl92ee_phy_query_bb_reg()`, `rtl92ee_phy_set_bb_reg()`, `rtl92ee_phy_query_rf_reg()`, `rtl92ee_phy_set_rf_reg()`; config loaders `rtl92ee_phy_mac_config()`, `rtl92ee_phy_bb_config()`, `rtl92ee_phy_rf_config()`, `rtl92ee_phy_config_rf_with_headerfile()`; runtime controls `rtl92ee_phy_set_bw_mode()`, `rtl92ee_phy_sw_chnl()`, `rtl92ee_phy_set_txpower_level()`, `rtl92ee_phy_set_rf_power_state()`; calibration entry points `rtl92ee_phy_iq_calibrate()` and `rtl92ee_phy_lc_calibrate()`.
- Dependencies: relies on register/bit macros from `reg.h`, radio/PHY enums from shared rtlwifi headers, compiled configuration arrays from `table.h`, RF-specific helpers in `rf.c`, DM helpers (`rtl92ee_dm_write_dig`, `rtl92ee_dm_write_cck_cca_thres`), and shared state in `rtl_priv->phy`, `rtl_priv->efuse`, `rtl_priv->rtlhal`.
- Integration role: this is the chip’s physical-layer backend. `hw.c` uses it during bring-up and on later channel/bandwidth/power transitions; scan and rate-control paths also depend on its tx-power and calibration logic.
- Risks: highly stateful and timing-sensitive; many polling loops and repeated write/readback retries assume working MMIO. `RT_CANNOT_IO(hw)` is hardcoded `false` in the header, so guard paths are inert. `rtl92ee_phy_set_bw_mode()` ignores its `ch_type` parameter and just reuses `current_chan_bw`. `_rtl92ee_phy_init_tx_power_by_rate()` uses nested `for (; var < ...; ++var)` loops without resetting inner indices, which looks like a real initialization bug.
- Study notes: follow the layers in order: BB/RF register primitives -> header-array loaders -> tx-power table storage/conversion -> channel/bandwidth switching -> calibration. The tx-power path is split between EEPROM parsing in `hw.c` and application/programming here.
