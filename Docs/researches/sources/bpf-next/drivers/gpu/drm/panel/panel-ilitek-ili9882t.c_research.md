# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9882t.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9882t.c`
- Purpose: DRM MIPI-DSI panel driver for ILI9882T-class panels, including one IL79900A-based Tianma panel with DSC compression enabled.
- Important symbols: `struct panel_desc` carries mode, DSC config, bpc, size, DSI format/flags, lane count, and a panel-specific `init()` callback; `struct ili9882t` stores four regulators, enable GPIO, orientation, and optional `drm_dsc_config`. `tianma_il79900a_dsc` is the visible DSC PPS source.
- Configuration/data: two panel variants are described: `starry_ili9882t_desc` (1200x1920) and `tianma_tl121bvms07_desc` (1600x2560, DSC, 3 lanes). `starry_ili9882t_init()` and `tianma_il79900a_init()` are long vendor register scripts that own the full power-on command flow, including sleep exit and display-on.
- Dependencies/integration: uses DRM panel, MIPI-DSI multi-write helpers, DRM DSC packing (`drm_dsc_pps_payload_pack()`), multiple regulators, GPIO reset/enable sequencing, and `drm_panel_of_backlight()`. Probe installs `dsi->dsc` when a descriptor supplies compression metadata.
- Risks/study notes: `ili9882t_prepare()` error unwinding is incomplete: failed `pp1800` enable leaves `pp3300` on, and later failures only turn off `avee/avdd/pp1800`, not `pp3300`. `ili9882t_disable()` permanently clears `MIPI_DSI_MODE_LPM` from `dsi->mode_flags` and the code never restores descriptor flags before the next prepare, so later init traffic may run with altered transfer mode. The Tianma path is interesting because it mixes vendor page writes with standard DSC PPS + compression-mode commands.
