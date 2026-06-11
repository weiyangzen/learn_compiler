# Research: sources/bpf-next/drivers/gpu/drm/stm/dw_mipi_dsi-stm.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/dw_mipi_dsi-stm.c`
- Purpose: STM wrapper around Synopsys DesignWare MIPI DSI host, including STM-specific PLL/PHY programming and an internal exported pixel clock.
- Important symbols: `struct dw_mipi_dsi_stm`, register definitions for wrapper/PLL, PLL search helpers `dsi_pll_get_params()` / `dsi_pll_get_clkout_khz()`, custom `clk_ops` for `txbyte_clk`, DSI PHY ops (`init`, `power_on/off`, `get_lane_mbps`, `get_timing`), mode validator `dw_mipi_dsi_stm_mode_valid()`.
- Dependencies: DW MIPI DSI bridge library (`dw_mipi_dsi_probe/remove`), Linux clk/regulator/PM APIs, DRM MIPI DSI helpers, display mode validation enums, MMIO polling.
- Integration role: bound as `"st,stm32-dsi"` platform driver; it supplies a `dw_mipi_dsi_plat_data` with STM-specific PHY callbacks so the generic DW host can attach into the STM display pipeline.
- Risks: several timeout/error paths log and continue instead of failing (`REGU`, `PLL` waits); `dsi_pll_get_params()` returns success even if only the initial zeroed params remain; lane clock clamping can silently alter requested timings.
- Study notes: non-burst `mode_valid()` is the most policy-heavy part: it checks achievable pixel clock tolerance, DSI short-packet porch constraints, and whether LP transitions fit in HFP/HBP.
