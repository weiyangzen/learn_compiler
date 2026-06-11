# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-kingdisplay-kd097d04.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-kingdisplay-kd097d04.c`
- Purpose: DRM panel driver for the Kingdisplay KD097D04 MIPI-DSI panel.
- Important symbols: `kingdisplay_panel`, `kingdisplay_panel_cmd`, and the flat `init_code[]` table; unlike more structured drivers, every init step is a 2-byte generic write.
- Configuration/integration: `probe()` fixes 4 lanes, RGB888, and video burst/LPM/no-EOT mode flags; `default_mode` is 1536x2048 at 229 MHz; resources are regulator `"power"` and optional `"enable"` GPIO plus backlight from DT.
- Runtime flow: `prepare()` enables power, delays per datasheet timing comments (`T2`, `T4`, `T6`, `T7`), sends the entire vendor init stream with `mipi_dsi_generic_write()`, exits sleep, then turns the display on; `disable()` and `unprepare()` send normal DCS off/sleep commands.
- Risks: the init stream is vendor-supplied and undocumented beyond comments; `enable_gpio` is obtained with `devm_gpiod_get_optional()` but later used unconditionally, so the code relies on GPIO helpers tolerating `NULL`.
- Study notes: compared with Khadas/Leadtek drivers, this one is simpler and shows the “generic write per register pair” style often used when the controller is not DCS-oriented.
