# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-ls043t1le01.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-ls043t1le01.c`
- Purpose: MIPI-DSI video-mode driver for a Sharp LS043T1LE01 panel using a Novatek controller, with a short custom init sequence and fixed 540x960 timing.
- Important symbols: `struct sharp_nt_panel`; `sharp_nt_panel_init()` exits sleep, selects Novatek two-lane operation via command `0xae`, and sets 24-bit pixel format for both MCU and RGB interfaces; `sharp_nt_panel_on/off()` wrap display state changes.
- Control flow: `prepare()` enables `avdd`, runs a reset toggle sequence if GPIO exists, initializes the controller, then turns display on; `unprepare()` turns display off, enters sleep, disables power, and pulls reset low.
- Dependencies/integration role: standard DRM DSI panel with 2 data lanes, RGB888 format, and video/sync-pulse/HSE/non-continuous/no-EOT mode flags; backlight is resolved from DT via `drm_panel_of_backlight()`.
- Risks/study notes: `sharp_nt_panel_off()` clears `MIPI_DSI_MODE_LPM` before sending off/sleep commands, unlike init/on, so transport-mode assumptions differ across states; reset GPIO acquisition is treated as optional-after-error by logging and nulling it rather than failing probe; the driver is hand-written enough that controller semantics are somewhat understandable compared with generator output.
