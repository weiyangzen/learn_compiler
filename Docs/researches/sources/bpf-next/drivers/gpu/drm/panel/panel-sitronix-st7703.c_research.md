# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7703.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7703.c`
- Purpose: DSI DRM panel driver for Sitronix ST7703-family panels, with several per-device vendor initialization sequences.
- Important symbols/configuration: `struct st7703_panel_desc` carries mode, DSI lane count, mode flags, pixel format, and `init_sequence()`. `struct st7703` adds reset GPIO, `vcc`/`iovcc`, orientation, and a debugfs directory.
- Core behavior: `st7703_prepare()` powers regulators and toggles reset; `st7703_enable()` runs the descriptor init sequence, exits sleep, waits 120 ms, and turns the display on using `mipi_dsi_multi_context` so errors accumulate across long command batches.
- Dependencies/integration: pure MIPI DSI driver with DT match table, backlight hookup through `drm_panel_of_backlight()`, advertised bus format via `drm_display_info_set_bus_formats()`, and optional debugfs support.
- Extra tooling: debugfs `allpixelson` issues `ST7703_CMD_ALL_PIXEL_ON`, waits user-selected seconds, then force-cycles the panel by calling DRM panel disable/unprepare/prepare/enable.
- Risks/study notes: initialization is dominated by large vendor command lists, often noted as panel-vendor supplied or clone-specific; some init sequences already issue sleep-out before `st7703_enable()` does it again, so sequencing depends on controller tolerance; debugfs recovery path is intentionally unsafe outside debugging.
