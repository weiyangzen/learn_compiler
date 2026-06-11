# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx93-mipi-dsi.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx93-mipi-dsi.c`
This is the i.MX93 MIPI DSI host/PHY integration driver built around Synopsys `dw_mipi_dsi`. Its main value is the custom D-PHY PLL programming, mode validation/fixup against local clocks, and bus-format adaptation into the DW DSI core.

Important symbols and configuration: `struct imx93_dsi` stores regmap, pixel/config/reference clocks, `dw_mipi_dsi` instance, cached phy options, and current DSI pixel format. The PLL logic is substantial: `dphy_pll_get_configure_from_opts()` searches `(M,N)` respecting ref clock, Fout, and VCO divider limits; lookup tables `vco_prop_map`, `hsfreqrange_map`, and `hstt_table` encode databook tuning. `dphy_pll_configure()` writes `DSI_REG`, `DSI_WRITE_REG0`, and `DSI_WRITE_REG1`, enables `clk_ref`, and pulses `UPDATE_PLL`. `imx93_dsi_phy_ops` exposes `.init`, `.power_off`, `.get_lane_mbps`, and `.get_timing` to DW DSI. `imx93_dsi_mode_valid()` combines clock-rounding validation with PHY feasibility checks.

Dependencies and integration: depends on syscon regmap from `fsl,media-blk-ctrl`, three clocks (`pix`, `phy_cfg`, `phy_ref`), DRM DSI helpers, generic MIPI D-PHY config generation, and DW MIPI DSI platform hooks. `imx93_dsi_get_input_bus_fmts()` constrains upstream input to RGB888 for RGB888/RGB666/FIXED outputs, or RGB565 for RGB565 output. `imx93_dsi_host_attach()` captures the attached panel/bridge pixel format.

Risks and study notes: PLL code is sensitive to ref clock validity (`2-64 MHz`) and supported lane data rates (`80-2500 Mbps`); bad DT clocking fails probe or mode validation. `imx93_dsi_phy_init()` mutates display mux mapping bits based on DSI format before PLL init, so format selection correctness matters for both electrical and pixel interpretation. Timing tables and formulas are hard-coded from vendor databooks; any silicon revision differences would require careful audit.
