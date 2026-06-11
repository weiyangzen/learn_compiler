# Research: sources/bpf-next/drivers/gpu/drm/rockchip/dw-mipi-dsi2-rockchip.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/dw-mipi-dsi2-rockchip.c`
- Purpose: Rockchip glue for Synopsys DW MIPI DSI2 host, mainly using regmap-backed host access plus optional external DCPHY configuration.
- Important symbols: `struct dw_mipi_dsi2_rockchip`, `grf_field_write()`, `dw_mipi_dsi2_get_lane_mbps()`, `dw_mipi_dsi2_phy_get_iface()`, `dw_mipi_dsi2_phy_get_timing()`, encoder atomic callbacks, host attach/detach, per-SoC `rockchip_dw_dsi2_chip_data`.
- Integration role: much thinner than the DSI v1 driver; it mostly adapts generic `dw_mipi_dsi2` callbacks to Rockchip GRF wiring and DRM encoder state.
- Dependencies: DW MIPI DSI2 bridge core, MIPI DSI helpers, external PHY framework, GRF syscon/regmap, Rockchip DRM encoder helpers.
- Notable behavior: lane-rate calculation enforces SoC-specific per-lane maxima and inflates bandwidth in burst video mode. Encoder enable writes GRF color-depth bits based on the chosen DSI pixel format.
- Risks: `grf_field_write()` checks `if (!field)` even though `field` is always an array element, so “missing field” is not really represented. The driver assumes `max_data_lanes = 4` in probe instead of deriving from chip data.
- Study notes: compared with the older DSI driver, this file is more about policy translation than raw PHY programming.
