# Research: sources/bpf-next/drivers/gpu/drm/rockchip/dw-mipi-dsi-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/dw-mipi-dsi-rockchip.c`
- Purpose: Rockchip glue for Synopsys DW MIPI DSI v1 host, including internal DPHY programming, optional external PHY support, dual-DSI pairing, and optional reuse of the controller as a generic MIPI DPHY provider.
- Important symbols: `struct dw_mipi_dsi_rockchip`, `dw_mipi_dsi_phy_init()`, `dw_mipi_dsi_get_lane_mbps()`, `dw_mipi_dsi_phy_get_timing()`, host attach/detach callbacks, DPHY `phy_ops`, `dw_mipi_dsi_rockchip_bind()`, large per-SoC `rockchip_dw_dsi_chip_data` tables.
- Integration role: binds the generic `dw_mipi_dsi` core into Rockchip DRM and also exposes a PHY consumer/provider path for SoCs where the DSI controller’s DPHY can be used externally.
- Dependencies: DW MIPI DSI bridge core, DRM encoder helpers, syscon/regmap, clk/PM/PHY frameworks, device-tree graph helpers, Rockchip encoder helpers.
- Notable behavior: internal PLL setup is computed from display mode and reference clock; if an external PHY exists, the driver delegates timing via `phy_mipi_dphy_get_default_config()`. Dual-DSI support uses DT graph inspection plus a forced synchronous probe to safely locate the sibling controller.
- Risks: `usage_mode` arbitration is critical because the block can act as DSI host or PHY provider but not both. Dual-DSI pairing depends on DT topology and `clock-master` properties. Manual PHY register programming is highly hardware-specific and table-driven.
- Study notes: this file mixes three layers: DRM encoder glue, DW host callbacks, and direct DPHY analog programming. The split between internal-PLL and external-PHY paths is the main thing to track.
