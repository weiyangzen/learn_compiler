# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36523.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36523.c`
- Purpose: DRM MIPI-DSI panel driver for Novatek NT36523 panels, supporting three panel variants via `panel_desc`: Xiaomi Elish BOE, Xiaomi Elish CSOT, and Lenovo J606F BOE.
- Important symbols/config: `struct panel_info` holds DRM panel state, DSI endpoints, regulator/GPIO/backlight; `struct panel_desc` defines mode tables, DSI parameters, init callback, dual-DSI flag, and whether brightness is driven through DCS. `DSI_NUM_MIN` plus `is_dual_dsi` controls how many DSI devices are attached.
- Dependencies/integration: Uses DRM panel hooks, `mipi_dsi_*_multi()` helpers, OF graph lookup for secondary DSI, regulator `vddio`, reset GPIO, panel orientation from DT, and either `drm_panel_of_backlight()` or an internally created DCS backlight device.
- Risks: The large init sequences are opaque “magic” register scripts with no datasheet backing; dual-DSI registration/attach path is fragile around OF graph correctness; backlight helpers temporarily clear `MIPI_DSI_MODE_LPM`, so concurrent command assumptions matter.
- Study notes: `nt36523_prepare()` powers `vddio`, runs a specific reset pulse train, then variant init; `nt36523_disable()/unprepare()` send display-off/sleep to each DSI link and then assert reset/cut power. `j606f_boe_desc` enables internal DCS backlight, while Elish variants depend on external backlight wiring.
