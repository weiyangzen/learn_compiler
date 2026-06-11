# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-jdi-fhd-r63452.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-jdi-fhd-r63452.c`
- Purpose: compact command-mode DRM MIPI-DSI panel driver for a JDI Full-HD R63452 panel.
- Important symbols: `struct jdi_fhd_r63452` only stores panel, DSI device, and reset GPIO. `jdi_fhd_r63452_reset()` implements the hardware reset pulse train; `jdi_fhd_r63452_on()` and `_off()` send the full command-mode enable/disable sequences.
- Configuration/data: single built-in mode `1080x1920@60` with physical size `64x114 mm`. Probe hardcodes 4 lanes, RGB888, and `MIPI_DSI_MODE_VIDEO_BURST | MIPI_DSI_CLOCK_NON_CONTINUOUS`, and sets `prepare_prev_first = true`.
- Dependencies/integration: pure DSI + reset GPIO driver, plus OF backlight hookup. The command sequence mixes generic writes and DCS commands and toggles `MIPI_DSI_MODE_LPM` around low-power control traffic.
- Risks/study notes: there is no explicit regulator handling in this file, so supply management must be external to the driver. The power-on command order is vendor-specific and unusual compared to standard DCS flows (`set_display_on` precedes `exit_sleep_mode`), so it should be treated as hardware-derived rather than generalized logic. Unprepare intentionally swallows panel-off errors after asserting reset.
