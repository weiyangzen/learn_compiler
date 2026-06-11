# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.c`
- Purpose: main RTL8192DU PHY/baseband/RF control implementation. It owns BB register access, MAC/BB/RF table programming, band/bandwidth/channel switching, IQK/LCK calibration, RF power-state transitions, and PA bias initialization.
- Important symbols/config: large static channel/register parameter tables (`rf_reg_pram_c_5g`, `rf_reg_param_for_c_cut_2g`, `rf_imr_param_normal`, `targetchnl_{2g,5g}`) drive per-band/per-channel RF programming. Exported entry points include `rtl92du_phy_bb_config`, `rtl92du_phy_rf_config`, `rtl92du_phy_set_bw_mode`, `rtl92du_phy_sw_chnl`, `rtl92du_phy_iq_calibrate`, `rtl92du_phy_lc_calibrate`, `rtl92du_phy_set_rf_power_state`, and `rtl92du_update_bbrf_configuration`.
- Dependencies: heavily coupled to rtlwifi core helpers (`rtl_read_*`, `rtl_write_*`, `rtl_set_bbreg`, `rtl_set_rfreg`, debug macros), rtl8192d-common PHY/RF helpers (`rtl92d_*`), USB speed detection, efuse contents, and the table arrays from `table.c`. `rf.c` provides cross-PHY power-up/power-down helpers.
- Integration role: this is the hardware-sequencing layer consumed by HAL ops in `sw.c`; most runtime radio behavior funnels through `rtl92du_phy_sw_chnl()` and the calibration helpers it calls.
- Risks: state is spread across many flags (`during_mac1init_radioa`, `during_mac0init_radiob`, `sw_chnl_inprogress`, `set_bwmode_inprogress`, `lck_inprogress`) with many side effects; incorrect ordering can corrupt the “other” PHY in dual-MAC/dual-PHY mode. The code is table- and magic-value-heavy, has duplicated 2.4/5 GHz calibration logic, and relies on busy waits plus raw register pokes. Several paths are USB-high-speed-only, so behavior differs by bus speed.
- Study notes: trace init as `rtl92du_phy_bb_config()` -> `_rtl92du_phy_bb_config()` and `rtl92du_phy_rf_config()` -> `rtl92du_phy_rf6052_config()`. Trace runtime channel change as `rtl92du_phy_sw_chnl()` -> `_rtl92du_phy_reload_imr_setting()` -> `_rtl92du_phy_switch_rf_setting()` -> `rtl92du_phy_reload_iqk_setting()`.
