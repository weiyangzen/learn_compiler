# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_7nm.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_7nm.c`
- Purpose: 7nm/5nm/4nm/3nm-family unified PHY/PLL backend supporting many hardware revisions, D-PHY and C-PHY timing, bonded DSI, and exported byte/pixel clocks.
- Important symbols: `struct dsi_pll_7nm` adds separate locks for postdiv, pclk mux, and PLL bias reference counting; `dsi_pll_calc_dec_frac()` and `dsi_pll_config_hzindep_reg()` choose parameters based on many quirk tiers; `dsi_7nm_phy_enable()` is the large generation bring-up path handling DPHY/CPHY timing, REFGEN vote, VREG/strength/rescode programming, and timing register layouts; `dsi_7nm_set_continuous_clock()` toggles lane continuous-clock bits.
- Dependencies/configuration: uses `dsi_phy_7nm.xml.h`, `linux/bitfield.h`, `readl_poll_timeout_atomic`, and common timing helpers `msm_dsi_dphy_timing_calc_v4()` / `msm_dsi_cphy_timing_calc_v4()`; SoC-specific cfgs primarily differ in regulator current, address map, PLL rate bounds, and `quirks`.
- Integration role: this is the shared backend for a large SoC matrix from 7nm through 3nm; common code uses its hooks for enable/disable, PLL init, state save/restore, and optional continuous clock control.
- Risks: many hardware-revision branches and hard-coded analog values make regressions easy; `dsi_pll_config_hzindep_reg()` contains repeated writes to the same PFILT/IFILT registers, so later values silently override earlier ones; C-PHY path still carries TODO comments and shares much of the D-PHY bring-up logic; bias enable/disable depends on balanced reference counting.
- Study notes: compare quirks `V4_0`/`V4_1`/`V4_2`/`V4_3`/`V5_2`/`V7_2` first, because they explain most conditionals; clock tree is similar to 10nm but adds C-PHY parent selection and stronger concurrency protection.
