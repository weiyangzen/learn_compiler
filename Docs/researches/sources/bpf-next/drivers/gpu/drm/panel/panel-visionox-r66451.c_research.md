# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-r66451.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-r66451.c`
- Purpose: DSI DRM panel driver for the Visionox R66451 AMOLED panel, with DSC enabled and DCS backlight control.
- Important symbols/configuration: `struct visionox_r66451` stores two regulators and reset GPIO; probe allocates and attaches a `drm_dsc_config` directly to `dsi->dsc` with slice/count/bpp parameters.
- Core behavior: `prepare()` enables supplies, performs a reset pulse sequence, runs a long vendor init in `visionox_r66451_on()`, then enables DSI compression mode. `enable()` packs and sends DSC PPS, exits sleep, waits 120 ms, then sets display on. `disable()` sends display off and sleep in reverse.
- Dependencies/integration: MIPI DSI with compression, panel-created backlight, fixed mode via `drm_connector_helper_get_modes_fixed()`, and `prepare_prev_first = true`.
- Integration role: split between “analog/controller bring-up” in prepare and “protocol activation” in enable because PPS and display-on happen after DSC is configured.
- Risks/study notes: `visionox_r66451_off()` only clears `MIPI_DSI_MODE_LPM`, so most shutdown behavior is in `disable()` rather than `unprepare()`; physical dimensions are left `0`; DSC configuration is hard-coded in the driver and must stay consistent with the mode and host expectations.
