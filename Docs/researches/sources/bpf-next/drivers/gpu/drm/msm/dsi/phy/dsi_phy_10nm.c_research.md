# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_10nm.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_10nm.c`
- Purpose: 10nm DSI PHY implementation covering PLL programming, clock tree registration, lane tuning from DT, and PHY enable/disable.
- Important symbols: `struct dsi_pll_10nm` stores VCO state, post-divider lock, cached divider/mux state, and bonded-DSI slave pointer; `dsi_pll_calc_dec_frac()` and `dsi_pll_calc_ssc()` compute PLL parameters; `pll_10nm_register()` builds the exported clock topology (`vco`, out-div, bit clock, byte clock, pixel clock); `dsi_10nm_phy_enable()` programs timings and bring-up sequence; `dsi_10nm_phy_parse_dt()` parses tuning properties.
- Dependencies/configuration: depends on generated register headers `dsi.xml.h` and `dsi_phy_10nm.xml.h`; optional DT properties `qcom,phy-rescode-offset-top`, `qcom,phy-rescode-offset-bot`, `qcom,phy-drive-ldo-level`; uses `msm_dsi_dphy_timing_calc_v3()`; `dsi_phy_10nm_8998_cfgs` sets `DSI_PHY_10NM_QUIRK_OLD_TIMINGS`.
- Integration role: provides `dsi_phy_10nm_cfgs` and `dsi_phy_10nm_8998_cfgs` for the common driver; exposes byte/pixel PLL clocks through `provided_clocks`; save/restore hooks allow common code to recover PLL state after PHY reset.
- Risks: many register values are fixed magic numbers; bonded mode depends on global `pll_10nm_list[]` and `phy->usecase`; lane 0 is hard-coded for LPRX/CDRX and lane swap is marked TODO; `pll_init()` saves state for handover with a TODO indicating this is temporary.
- Study notes: tuning config is per-lane but encoded as signed DT values masked into 6-bit fields; old-timing quirk only changes lane TX control behavior, while timing generation still uses v3 formulas.
