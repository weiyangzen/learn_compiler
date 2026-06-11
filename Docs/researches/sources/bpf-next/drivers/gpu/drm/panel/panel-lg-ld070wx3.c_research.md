# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lg-ld070wx3.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-ld070wx3.c`
- Purpose: Minimal DSI panel driver for the LG LD070WX3-SL01.
- Important symbols: `lg_ld070wx3_prepare()` is the core: bulk-enable `"vdd"`/`"vcc"`, wait 115 ms, soft-reset the panel, then send a few vendor/test-mode writes (`0xae`, `0xee`, `0xef`, `0xf2`) through `mipi_dsi_multi_context`.
- Configuration/integration: fixed mode is 800x1280 at 60 Hz; the driver uses `devm_regulator_bulk_get_const()`, `drm_panel_of_backlight()`, and `devm_mipi_dsi_attach()`. DSI transport is 4 lanes, RGB888, `MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_LPM`.
- Runtime flow: prepare powers and configures the panel; unprepare only enters sleep mode, disables supplies, and enforces a 1 s power-off interval.
- Risks: there is no explicit display-on/display-off command pair, so bring-up relies on the controller’s behavior after soft reset and vendor writes; the 115 ms delay is comment-derived rather than enforced by symbolic timing constants.
- Study notes: the driver is intentionally narrow and shows the “just enough vendor setup around standard DCS sleep handling” pattern.
