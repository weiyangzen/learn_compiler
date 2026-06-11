# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/dw_drm_dsi.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/dw_drm_dsi.c`
- Purpose: DesignWare MIPI DSI host driver for Hi6220/Kirin, handling PHY timing, PLL parameter derivation, encoder hooks, DSI host registration, and bridge attachment.
- Important symbols/config: `dsi_calc_phy_rate()` and `dsi_get_phy_params()` derive PLL/timing values from requested lane rate; `dsi_set_mipi_phy()` programs PHY test interface registers; encoder validation checks a specific common-denominator relation between adjusted pixel clock and lane byte clock.
- Dependencies: clocks, platform resources, component framework, DRM encoder/bridge helpers, MIPI DSI host API, register helpers from `dw_dsi_reg.h`.
- Integration role: downstream output component bound by the Kirin DRM master; bridges the ADE CRTC to an external panel/bridge attached to DSI port 1.
- Risks/study notes: only RGB888 is really handled; validation heuristic `mode->clock/dsi->lanes == lane_byte_clk_kHz/3` is narrow and worth scrutiny; many PHY calculations use chip-specific constants with no bounds checking beyond frequency table search.
