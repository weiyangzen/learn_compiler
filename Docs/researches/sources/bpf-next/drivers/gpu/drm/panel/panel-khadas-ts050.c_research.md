# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-khadas-ts050.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-khadas-ts050.c`
- Purpose: MIPI-DSI DRM panel driver for two Khadas TS050 variants, selected by DT compatibles `khadas,ts050` and `khadas,ts050v2`.
- Important symbols: `khadas_ts050_panel`, `khadas_ts050_panel_cmd`, and `khadas_ts050_panel_data` abstract a panel instance plus a variant-specific init table; `ts050_init_code` and `ts050v2_init_code` are the core vendor programming payloads.
- Configuration/integration: `khadas_ts050_panel_probe()` hard-codes 4 DSI lanes, `MIPI_DSI_FMT_RGB888`, and video burst/LPM/no-EOT flags; `default_mode` is 1080x1920 at 160 MHz; power comes from regulator `"power"` plus required `"reset"` and `"enable"` GPIOs and optional DT backlight binding.
- Runtime flow: `prepare()` powers rails, toggles GPIOs, emits a few undocumented page-select writes, streams the init table with `mipi_dsi_dcs_write()`, then exits sleep, enables TE, and turns display on; `disable()` and `unprepare()` send display-off / sleep-in and cut power.
- Risks: much of the sequence is explicitly undocumented vendor protocol; some early DCS writes in `prepare()` ignore return values; variant tables are hard to audit manually, and `ts050v2_init_code` includes at least one suspicious size/data pairing (`0xCC` declares size 2 with one explicit byte).
- Study notes: this is a good example of the common Linux DRM “descriptor + init blob” pattern for smartphone-style DSI panels, with almost all hardware knowledge encoded in opaque command arrays.
