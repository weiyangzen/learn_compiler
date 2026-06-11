# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83112b.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83112b.c`
- Purpose: DRM MIPI-DSI driver for one HX83112B-based panel with built-in DCS backlight creation.
- Important symbols: `struct hx83112b_panel`, static `hx83112b_supplies[]` (`iovcc`, `vsn`, `vsp`), `hx83112b_on()`/`hx83112b_off()`, `hx83112b_bl_update_status()` for DCS brightness updates.
- Configuration/data: fixed 1080x2160 mode; DT compatible `djn,98-03057-6598b-i`. Probe uses `devm_regulator_bulk_get_const()` and always creates a DCS backlight with 12-bit range.
- Dependencies: regulator bulk API, backlight core, DRM panel, MIPI DSI/DCS helpers.
- Integration role: self-contained panel node that does not rely on `drm_panel_of_backlight()`, instead exposing brightness over DCS `set_display_brightness_large()`.
- Risks: no explicit `.disable` panel op; power-off happens in `unprepare()` via `hx83112b_off()`. Backlight update clears `MIPI_DSI_MODE_LPM`, but init path does not explicitly manage LPM beyond default mode flags. Command stream is mostly undocumented.
- Study notes: good example of mixing fixed timing, DCS tear-on/brightness setup, and a software-created backlight device.
