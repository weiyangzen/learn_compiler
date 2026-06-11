# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.c`
- Purpose: shared BB/RF register access, RF serial I/O, calibration helpers, IQK matrix application, and RF-path register-definition setup for RTL8723-family devices.
- Important symbols/config: `rtl8723_phy_query_bb_reg`, `rtl8723_phy_set_bb_reg`, `rtl8723_phy_rf_serial_read/write`, `rtl8723_phy_init_bb_rf_reg_def`, `rtl8723_phy_set_sw_chnl_cmdarray`, IQK helpers like `rtl8723_phy_path_a_fill_iqk_matrix`, `rtl8723_phy_path_adda_on`, `rtl8723_phy_pi_mode_switch`.
- Dependencies/integration: exported GPL symbols used by chip-local PHY/RF code. It binds abstract `rtl_phy->phyreg_def[]` fields to concrete BB/RF register addresses from `../rtl8723ae/reg.h`, which is notable because the common layer is using AE register naming for shared hardware blocks.
- Risks/study notes: `RT_CANNOT_IO(hw)` is defined as `false` in the header, so the visible I/O guards are placeholders rather than real protection. Many helpers manipulate calibration state through hard-coded register addresses and masks; changes require chip-sequence awareness, not just C-level reasoning.
