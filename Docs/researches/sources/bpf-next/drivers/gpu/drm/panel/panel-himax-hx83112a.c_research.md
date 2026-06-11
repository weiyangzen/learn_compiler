# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83112a.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83112a.c`
- Purpose: single-panel HX83112A DRM MIPI-DSI driver generated from vendor DT settings.
- Important symbols: `struct hx83112a_panel` stores DSI device, bulk supplies (`vdd1`, `vsn`, `vsp`), and reset GPIO. `hx83112a_on()` is the full initialization sequence; `hx83112a_reset()` performs a 0-1-0 reset pulse pattern.
- Configuration/data: one fixed `hx83112a_mode` at 1080x2340@60; `hx83112a_of_match[]` matches `djn,9a-3r063-1102b`.
- Dependencies: regulator bulk API, GPIO, DRM panel core, DSI multi-write helpers, `drm_connector_helper_get_modes_fixed()`.
- Integration role: minimal fixed-function panel driver that expects a DT backlight and attaches as a 4-lane RGB888 video-burst/HSE/non-continuous-clock DSI panel.
- Risks: init sequence is monolithic and opaque; no descriptor layer for reuse. `hx83112a_disable()` toggles off/sleep but leaves backlight policy to the external backlight device. No orientation handling.
- Study notes: unlike `hx83102`, this driver performs sleep-out/display-on inside the init helper itself, so `prepare()` is effectively “power + reset + full panel-on”.
