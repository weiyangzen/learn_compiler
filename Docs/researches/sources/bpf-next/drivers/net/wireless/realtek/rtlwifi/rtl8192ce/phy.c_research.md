# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/phy.c`
- Purpose: rtl8192ce PHY-layer glue between common PHY logic and rtl8192ce-specific tables/register programming.
- Important symbols: `rtl92c_phy_query_rf_reg()` and `rtl92ce_phy_set_rf_reg()` wrap RF register access with `rf_lock` and choose 3-wire vs deprecated FW path; `rtl92c_phy_mac_config()` and `rtl92c_phy_bb_config()` drive MAC/BB init; `_rtl92ce_phy_config_bb_with_headerfile()` and `_rtl92ce_phy_config_bb_with_pgheaderfile()` materialize table data from `table.c`; `rtl92c_phy_config_rf_with_headerfile()` loads radio tables; `rtl92ce_phy_set_bw_mode_callback()` applies BB/RF bandwidth changes; `_rtl92ce_phy_lc_calibrate()` handles LC calibration; `_rtl92ce_phy_set_rf_power_state()` implements ERFON/ERFOFF/ERFSLEEP transitions.
- Dependencies: shared common PHY layer (`phy_common.h`), chip tables (`table.h`), RF helpers (`rf.h`), power-save code (`ps.h`), PCI TX rings for sleep drain logic.
- Integration role: chip-specific implementation behind many `rtl_hal_ops` entries, especially BB/RF init and RF power-state transitions.
- Risks: typo drift between declarations (`rtl92ce_phy_bb_config` prototype vs `rtl92c_phy_bb_config` implementation); FW RF path is effectively unusable because common stubs are deprecated; power-state code mixes LED/UI actions, queue draining, and hardware toggles.
- Study notes: this file is the bridge between declarative table data and runtime PHY state; read it together with `table.c` and `phy_common.c`.
