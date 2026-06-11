# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.c

Source group: `group-002878-f58b8a1b9863`
Grouped report: `Docs/researches/groups/group-002878-f58b8a1b9863_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.c`
Purpose: main PHY-layer implementation for RTL8821AE/RTL8812AE. It owns BB/RF register access, MAC/BB/RF bring-up from table data, channel/bandwidth switching, per-rate TX power construction, IQ calibration, scan-time PHY pauses, and RF power-state transitions.

Important symbols/configuration:
- `rtl8821ae_phy_query/set_bb_reg`, `rtl8821ae_phy_query/set_rf_reg`: masked register helpers; RF access is serialized with `rtlpriv->locks.rf_lock`.
- `__rtl8821ae_phy_config_with_headerfile()`: generic interpreter for table-driven init arrays, including simple conditional blocks via `_rtl8821ae_check_positive()`.
- `_rtl8821ae_phy_bb8821a_config_parafile()`: init pipeline for tx-power limits, baseband tables, per-rate offsets, AGC table, and efuse-driven regulatory handling.
- `rtl8821ae_phy_switch_wirelessband()`, `rtl8821ae_phy_set_bw_mode_callback()`, `rtl8821ae_phy_sw_chnl_callback()`: reprogram BB/RF/RFE state for 2.4G vs 5G, 20/40/80 MHz, and channel changes.
- TX-power path is data-heavy: `_rtl8821ae_store_tx_power_by_rate()`, `_rtl8821ae_phy_store_txpower_by_rate_base()`, `_rtl8821ae_phy_convert_txpower_dbm_to_relative_value()`, `_rtl8812ae_phy_convert_txpower_limit_to_power_index()`, `_rtl8821ae_get_txpower_index()`.
- Calibration path is mostly 8821A-only here: `_rtl8821ae_phy_iq_calibrate()` plus many `_rtl8821ae_iqk_*` helpers; `rtl8812ae_phy_iq_calibrate()` is an empty stub.

Dependencies/integration:
- Pulls chip-wide state from `rtl_priv`, `rtl_phy`, `rtl_hal`, `rtl_efuse`, `rtl_dm`, `rtl_mac`, PCI TX rings, and cfg ops.
- Consumes register/bit definitions from `reg.h`, power tables/header arrays from `table.h`, RF helpers from `rf.h`, and coexist/PS hooks from neighboring rtlwifi code.
- Uses efuse/autoload values to derive crystal cap, RFE settings, tx-power bases, regulatory limits, and band-specific defaults.

Risks:
- `_rtl8812ae_phy_get_txpower_limit()` has a suspicious 5G non-WW lookup: `txpwr_limit_5g[regu][chnl][sec][chnl][rf_path]` uses `chnl` twice and appears to skip bandwidth indexing.
- `RT_CANNOT_IO(hw)` gates many unsafe accesses, but in `phy.h` it is hardcoded to `false`, so these checks currently never suppress I/O.
- Several features are stubbed or partial: `rtl8812ae_phy_iq_calibrate()`, `rtl8821ae_phy_lc_calibrate()`, and many RF-path cases only handle A/B.
- The file mixes RTL8821AE and RTL8812AE behavior heavily; many branches depend on `hw_type`, `version`, and `rfe_type`, so cross-chip regressions are easy.

Study notes:
- Read this file in layers: register helpers -> table parser -> tx-power table parsing -> channel/bandwidth switching -> IQK/power state.
- The “PG header” flow does not directly write hardware; it first captures per-rate data into `rtlphy->tx_power_by_rate_offset`, then later derives relative offsets and limits.
