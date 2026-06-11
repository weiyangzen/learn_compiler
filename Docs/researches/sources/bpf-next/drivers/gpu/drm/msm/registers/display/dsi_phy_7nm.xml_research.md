# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_7nm.xml

Source group: `group-001726-4b443f416ae7`
Grouped report: `Docs/researches/groups/group-001726-4b443f416ae7_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_7nm.xml`
- Purpose: 7nm DSI PHY register model with common block, 5-lane block, and a very large PLL block.
- Important symbols: `DSI_7nm_PHY_CMN` provides meaningful power/clock bits (`CLK_CFG1`, `CTRL_0`, lane shutdowns, timing controls, status); `DSI_7nm_PHY` models 5 lanes with pin swap/LP RX/TX control; `DSI_7nm_PHY_PLL` is extensive, covering divider start values, SSC, gain/filter tuning, lock/fast power-up, FLL, debug, and status.
- Dependencies/config: self-contained but clearly designed for generation-specific driver selection. Comments document a known offset swap on SM8750 for two PLL status registers and intentionally avoid dual-defining them.
- Integration role: modern DSI PHY backend with much richer PLL and power-management support than older nodes.
- Risks: register volume and duplicated mode-specific divider/SSC tables make mistakes easy. The commented SM8750 offset caveat shows the map already straddles incompatible hardware revisions.
- Study notes: begin with `CTRL_0`, `CLK_CFG1`, `PHY_STATUS`, then trace PLL bring-up through `DECIMAL_DIV_START*`, `FRAC_DIV_START*`, `SSC_*`, `PLL_*_RATE_*`, and lock/status registers.
