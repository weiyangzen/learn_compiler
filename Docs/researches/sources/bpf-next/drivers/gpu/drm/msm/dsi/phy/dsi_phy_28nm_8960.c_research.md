# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_28nm_8960.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_28nm_8960.c`
- Purpose: older 28nm/8960-family PHY and PLL implementation with a custom byte-clock divider model.
- Important symbols: `get_vco_mul_factor()` chooses the VCO-to-byte-clock multiplication ratio; `struct clk_bytediv` plus `clk_bytediv_ops` make byte clock the main public rate-programming entry point; `dsi_pll_28nm_clk_set_rate()` uses a feedback divider and preferred ref-divider ratio; `dsi_28nm_phy_calibration()` performs explicit regulator/PHY calibration before lane/timing programming.
- Dependencies/configuration: uses 27 MHz reference (`VCO_REF_CLK_RATE` differs from other DSI PHYs here); relies on `dsi_phy_28nm_8960.xml.h` macros and common `msm_dsi_dphy_timing_calc()`.
- Integration role: exported via `dsi_phy_28nm_8960_cfgs`; save/restore tracks three post-dividers and VCO rate; public clocks are byte and pixel outputs only.
- Risks: calibration loop busy-waits with a fixed retry budget and no hard error reporting if it exhausts; clock naming offsets by `phy->id + 1`, which differs from other backends and is easy to miss; bit clock divider is implicit and derived from byte divider during prepare.
- Study notes: this is the most distinct PLL topology in the set; understanding `clk_bytediv_determine_rate()` is key because it hides the VCO multiplication strategy from consumers.
