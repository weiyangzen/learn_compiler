# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_dw_mipi_dsi.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_mipi_dsi.c`
- Purpose: Meson wrapper around the DW MIPI DSI host/controller for G12A-class hardware, managing top-level reset/clocking and the external D-PHY.
- Key symbols/config: `struct meson_dw_mipi_dsi`, `meson_dw_mipi_dsi_hw_init()`, D-PHY ops (`dw_mipi_dsi_phy_init/power_on/power_off/get_lane_mbps/get_timing/get_esc_clk_rate`), host attach/detach, and platform probe/remove.
- Dependencies/integration: Uses Linux PHY API, CCF clocks (`bit`, `px`), reset control `top`, DW MIPI DSI core (`dw_mipi_dsi_probe`), MIPI DSI device format/lanes, and top-register definitions from `meson_dw_mipi_dsi.h`. Integrates with encoder-side glue in `meson_encoder_dsi.c`.
- Risks/study notes: Timing tables are minimal and keyed only on `hdisplay`; unsupported formats are rejected except RGB888/RGB666. Bit clock exclusivity is acquired in init and released only on power-off, so lifecycle ordering matters. Probe has an explicit `-EIO` to `-EPROBE_DEFER` workaround for early clock lock failures.
