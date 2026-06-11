# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-rm69299.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-rm69299.c`
- Purpose: DRM MIPI-DSI panel driver for two Visionox RM69299 variants; wires panel power/reset, init command tables, display mode exposure, and optional DCS backlight into `drm_panel`/`mipi_dsi_driver`.
- Important symbols/config: `visionox_rm69299_panel_desc` selects mode/init sequence/brightness policy; large static `*_init_seq` arrays are the panel ABI; `prepare/unprepare` switch DSI LPM around DCS init/sleep/display on/off; probe fixes 4 lanes, `RGB888`, video mode, non-continuous clock, and OF compatibles `visionox,rm69299-1080p-display` / `visionox,rm69299-shift`.
- Dependencies/integration/risks/study: depends on regulators, reset GPIO, MIPI DCS helpers, and OF match data; `prepare_prev_first = true` affects bridge/panel sequencing; risks are table-driven magic values, hard-coded physical size, and direct `mode_flags` toggling around brightness reads/writes.
