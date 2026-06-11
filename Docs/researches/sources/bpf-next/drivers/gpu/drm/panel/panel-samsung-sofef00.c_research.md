# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-sofef00.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-sofef00.c`
- Purpose: generated DRM/MIPI-DSI driver for Samsung SOFEF00 / AMS628NW01, with explicit prepare/enable/disable/unprepare stages and simple DCS brightness control.
- Important symbols: `struct sofef00_panel`; level-2 test-key macros; `sofef00_panel_on()` performs exit-sleep, tear-on, and a small vendor register sequence; `ams628nw01_panel_mode` defines a fixed 1080x2280 mode.
- Control flow: `prepare()` enables three regulators (`vddio`, `vci`, `poc`), pulses reset, then runs panel init; `enable()` only sends `SET_DISPLAY_ON`; `disable()` runs display-off and sleep-entry; `unprepare()` only disables regulators. The split is cleaner than some vendor drivers because “on” and “display on” are separate.
- Backlight integration: creates a `BACKLIGHT_PLATFORM` device with 10-bit range and only implements `update_status`; brightness writes temporarily disable `MIPI_DSI_MODE_LPM`, then restore it.
- Dependencies/integration role: built on DRM panel helpers, DSI multi-context helpers, regulator bulk APIs, reset GPIO, and OF matches `samsung,sofef00` and `samsung,sofef00-ams628nw01`.
- Risks/study notes: `unprepare()` does not reassert reset, so hardware quiescing depends on power removal alone; `disable()` ignores the return value of `sofef00_panel_off()`, which may hide shutdown failures; the vendor init is compact, suggesting this panel depends mostly on standard DCS plus a few undocumented tweaks.
