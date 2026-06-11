# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ronbo-rb070d30.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ronbo-rb070d30.c`
- Purpose: minimal DRM `drm_panel` driver for Ronbo RB070D30 MIPI-DSI video panel. Lifecycle is simple: enable `vcc-lcd`, toggle `power`/`reset` GPIOs in `prepare()`, use DCS sleep exit/enter in `enable()/disable()`, and publish one fixed 1024x600 mode.
- Important symbols/config: `struct rb070d30_panel` holds DSI device, one regulator, and four GPIOs (`power`, `reset`, `updn`, `shlr`); `default_mode`; `rb070d30_panel_dsi_probe()` configures `MIPI_DSI_MODE_VIDEO | _BURST | _LPM`, `RGB888`, 4 lanes, plus optional DT backlight hookup.
- Dependencies/integration/risks: integrates via OF compatible `ronbo,rb070d30` and `module_mipi_dsi_driver()`. `updn`/`shlr` are forced low only once, implying board wiring matters. No panel ID/readback, no init command table, and no error recovery around `regulator_disable()`/GPIO failures, so this is timing- and board-assumption-heavy.
