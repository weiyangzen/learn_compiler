# Research: sources/bpf-next/drivers/gpu/drm/sprd/megacores_pll.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sprd/megacores_pll.c`
Purpose: D-PHY PLL/timing calculator and register programmer for the Sprd DSI path. Important symbols are `dphy_calc_pll_param()`, `dphy_set_pll_reg()`, `dphy_pll_config()`, and `dphy_timing_config()`, all operating on `dsi_context->pll` and a regmap-backed test interface; dependencies are `sprd_dsi.h`, regmap, and the panel HS rate. Risks/study notes: constants are clearly SoC-specific, validation is thin beyond band checks, and there is no readback-based confirmation that programmed values match hardware state.
