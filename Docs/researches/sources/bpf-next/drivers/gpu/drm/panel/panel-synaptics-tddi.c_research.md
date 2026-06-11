# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-synaptics-tddi.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-synaptics-tddi.c`
- Purpose: generic-ish Synaptics TDDI DSI panel driver that reads timing from DT and varies only a small set of per-compatible timing delays and lane counts.
- Important symbols/configuration: `struct tddi_panel_data` defines DSI lanes plus sleep/display on/off delays; `struct tddi_ctx` stores a runtime `drm_display_mode` loaded via `of_get_drm_panel_display_mode()`, regulator bulk state, reset/backlight GPIOs, and a backlight device.
- Core behavior: `prepare()` enables three supplies (`vio`, `vsn`, `vsp`), performs a reset pulse train, and sets the backlight GPIO low. `enable()` sends `WRITE_POWER_SAVE`, `WRITE_CONTROL_DISPLAY`, exits sleep, restores DCS brightness from the backlight state, then sets display on.
- Dependencies/integration: DSI video burst/no-HFP mode, fixed-format RGB888, devm regulator bulk lookup with constant supply descriptors, internally registered backlight, and connector mode from DT rather than static tables.
- Backlight behavior: `tddi_update_status()` only writes brightness if `ctx->panel.enabled` is true, relying on DRM panel core state tracking.
- Risks/study notes: there is no vendor-specific init table, so the driver assumes these panels are usable with standard DCS-only sequencing; correctness depends heavily on DT-provided timings and GPIO polarity; backlight GPIO and DCS brightness are both involved, so board wiring matters.
