# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-g2647fb105.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-g2647fb105.c`
- Purpose: MIPI DSI AMOLED panel driver for Visionox G2647FB105 with internal backlight registration and vendor-specific startup sequence.
- Important symbols/configuration: four regulators are fetched via `devm_regulator_bulk_get_const()`, plus a reset GPIO. Mode is fixed at 1080x2340. Backlight range is exposed as 0..2047 with default brightness 1023.
- Core behavior: `prepare()` bulk-enables supplies, performs a short reset pulse, then runs `visionox_g2647fb105_on()`, which writes several vendor pages/registers, enables TE, sets zero brightness initially, exits sleep, waits 100 ms, and turns display on.
- Dependencies/integration: MIPI DSI video burst + non-continuous clock + LPM, `prepare_prev_first = true`, internal backlight device using `mipi_dsi_dcs_set_display_brightness_large()`.
- Integration role: standard modern DSI panel driver shape with locally owned backlight rather than DT backlight linkage.
- Risks/study notes: `unprepare()` powers down even if `visionox_g2647fb105_off()` fails; reset polarity is active-high in probe but the reset helper drives high then low, so electrical semantics come from board wiring; the init script is entirely opaque vendor programming.
