# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7701.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7701.c`
- Purpose: DRM panel driver for Sitronix ST7701-based LCDs, supporting both MIPI DSI and SPI/DBI transport with a shared core.
- Important symbols/configuration: `struct st7701_panel_desc` is the main per-panel descriptor: mode, DSI lanes/format, gamma tables, voltage/timing knobs, sleep delay, and optional `gip_sequence()`. `struct st7701` stores transport-specific state plus panel/reset/regulators/orientation.
- Core behavior: `st7701_init_sequence()` computes register values from the advertised `drm_display_mode` (`LNESET`, `PORCTRL`, `INVSEL`) and descriptor voltages/biases, then writes BK0/BK1 command pages. `st7701_switch_cmd_bkx()` handles page switching, and `st7701_vgls_map()` translates discrete negative VGL values into controller codes.
- Dependencies/integration: integrates with DRM panel lifecycle (`prepare/enable/disable/unprepare/get_modes`), DT match data, backlight from `drm_panel_of_backlight()`, regulators, GPIO reset, panel orientation, MIPI DSI attach, or `mipi_dbi_spi_init()` for SPI panels.
- Panel-specific content: most of the file is panel data and opaque vendor GIP command streams (`ts8550b_*`, `rg28xx_*`, etc.), selected by OF compatible strings.
- Risks/study notes: command writes are mostly fire-and-forget via `ST7701_WRITE` and return values are ignored; many GIP sequences are explicitly undocumented vendor BSP copies; `st7701_vgls_map()` silently falls back to `0` on unmatched `vgl_mv`; transport split is clean, but descriptor correctness is critical because timing/voltage fields directly become register programming.
