# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.c

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.c`
- Purpose: PHY/BB/RF control and calibration core: BB/RF register accessors, MAC/BB/RF table programming from compiled arrays, TX power index derivation, bandwidth and channel switching, scan-time IO pausing, IQK/LCK calibration, RF path switch, and RF power state transitions.
- Important symbols/configuration: register accessors (`rtl88e_phy_query_*`, `rtl88e_phy_set_*`), table loaders (`phy_config_bb_with_headerfile`, `rtl88e_phy_config_rf_with_headerfile`), channel/bandwidth flow (`rtl88e_phy_set_bw_mode*`, `rtl88e_phy_sw_chnl*`), calibration stack (`rtl88e_phy_iq_calibrate`, `rtl88e_phy_lc_calibrate`, many `_rtl88e_phy_*iqk*` helpers), and RF power control (`rtl88e_phy_set_rf_power_state`).
- Dependencies: heavy dependence on generated tables/macros from `table.h`, RF definitions from `rf.h`, DM state from `dm.h`, EFUSE TX power data, and power-management state from `ps.h`/`rtl_ps_ctl`.
- Integration role: this is the low-level programming layer that `hw.c` and `dm.c` rely on for all radio/baseband state changes. Init, scan, channel change, thermal tracking, and recovery all pass through here.
- Risks: highly stateful, magic-number-heavy calibration code. `RT_CANNOT_IO(hw)` is defined as `false` in `phy.h`, so many “cannot I/O” guards are effectively disabled in this subset. `rtl88e_phy_set_bw_mode()` ignores its `ch_type` parameter and uses `rtlphy->current_chan_bw`; RF configuration is largely path-A specific because the chip is treated as `RF_1T1R` in this code path.
- Study notes: read in layers. First: BB/RF read/write primitives. Second: init-table loaders. Third: operational controls (TX power, bandwidth, channel). Last: IQK/LCK calibration, which is the densest and most hardware-specific part.
