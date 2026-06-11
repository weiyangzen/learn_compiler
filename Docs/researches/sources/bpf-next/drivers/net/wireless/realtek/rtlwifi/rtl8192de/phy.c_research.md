# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.c`
- Purpose: main PHY/BB/RF control path for RTL8192DE PCI, including BB/RF register access, MAC/BB/RF table loading, bandwidth/channel switching, band switching, IQK/LCK calibration, and RF power-state transitions.
- Important symbols/config: large static tuning tables for 2.4/5 GHz (`rf_reg_pram_c_5g`, `rf_reg_param_for_c_cut_2g`, `rf_imr_param_normal`, `targetchnl_*`, `curveindex_*`), DBI-assisted BB access in `rtl92d_phy_query_bb_reg`/`rtl92d_phy_set_bb_reg`, staged channel switch command engine via `struct swchnlcmd`, and calibration entry points `rtl92d_phy_iq_calibrate`, `rtl92d_phy_lc_calibrate`.
- Dependencies: heavy use of shared rtlwifi/rtl8192d helpers and register macros from `reg.h`, `def.h`, `phy_common.h`, `rf_common.h`, plus local data blobs in `table.c` and cross-file RF helpers in `rf.c`.
- Integration role: this is the hardware bring-up and retune core used by HAL ops; `sw.c` wires many of these functions into `rtl_hal_ops`, and `rf.c` supplies RF-table programming helpers invoked during init and band/channel changes.
- Risks: extremely stateful dual-MAC/dual-PHY logic (`during_mac1init_radioa`, `during_mac0init_radiob`, shared power sequencing), many hard-coded magic register values, calibration retry/timing sensitivity (`mdelay`, `udelay`), and several code paths gate correctness on band/channel assumptions with only warnings.
- Study notes: follow the call chain `rtl92d_phy_bb_config` -> `_rtl92d_phy_bb_config` -> table loaders, then `rtl92d_phy_sw_chnl` -> `_rtl92d_phy_sw_chnl_step_by_step` -> IMR/RF/IQK reload; the IQK matrix fill functions show how raw calibration results are converted into BB compensation registers.
