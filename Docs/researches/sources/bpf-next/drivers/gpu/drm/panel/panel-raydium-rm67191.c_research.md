# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm67191.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm67191.c`
- Purpose: Raydium RM67191 MIPI-DSI panel driver with vendor MCS script, runtime backlight via DCS, and support for multiple connector bus formats.
- Important symbols/config: `manufacturer_cmd_set[]` is a long table of `cmd,param` pairs sent with generic writes; `color_format_from_dsi_format()` maps DSI format to panel-specific DCS pixel format codes.
- Dependencies/integration: Uses optional reset GPIO, bulk regulators `v3p3` and `v1p8`, explicit backlight device registration, and standard DCS commands for tear mode, pixel format, sleep exit, and display on/off.
- Risks: Backlight paths clear LPM but do not restore it, unlike many other drivers here; that changes subsequent transport mode. `rad_panel_unprepare()` intentionally releases reset again after asserting it to keep the touch controller reachable, which is a non-obvious board-level compromise.
- Study notes: `prepare()` only powers and resets; the real panel programming happens in `enable()`. `video-mode` and `dsi-lanes` are DT-configurable, so bus behavior is less fixed than in most peer drivers.
