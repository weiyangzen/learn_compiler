# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-vtdr6130.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-vtdr6130.c`
- Purpose: Video-mode AMOLED panel driver for Visionox VTDR6130 using a long vendor DCS sequence plus standard DRM panel/backlight hooks.
- Important symbols/config: `visionox_vtdr6130_on()` emits the entire initialization/programming stream, then exits sleep and enables display; probe sets 4 DSI lanes, `RGB888`, `MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_NO_EOT_PACKET | MIPI_DSI_CLOCK_NON_CONTINUOUS`; exposes one 1080x2400@144 mode.
- Dependencies/integration/risks/study: depends on regulators, reset GPIO, DSI multi-context helpers, and raw backlight DCS writes; integration is straightforward `prepare/unprepare/get_modes`; risk is heavy reliance on fixed vendor payloads with no validation, plus no brightness readback.
