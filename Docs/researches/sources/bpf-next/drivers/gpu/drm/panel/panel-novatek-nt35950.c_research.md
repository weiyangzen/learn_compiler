# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35950.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35950.c`
- Purpose: Driver for NT35950-based panels, currently focused on a dual-DSI Sharp LS055D1SX04 design with optional scaling/compression/SRAM output behavior encoded per mode.
- Important symbols: `nt35950_panel_mode` stores the visible `drm_display_mode` plus controller policy bits (`enable_sram`, `is_video_mode`, `compression`, scaler fields, SPR fields); `nt35950_set_cmd2_page()`, `nt35950_set_data_compression()`, and `nt35950_inject_black_image()` are the core controller helpers.
- Configuration/integration: the descriptor says this panel is dual DSI, 4 lanes each; `probe()` looks up a second DSI host from OF graph port 1, registers a secondary DSI device, grabs four regulators (`vddio`, `avdd`, `avee`, `dvdd`), and keeps a connector pointer so runtime mode selection can match the active CRTC mode.
- Runtime flow: `prepare()` enables regulators in a strict order, resets the IC, programs compression/scaler/output state, enables TE, SPR, injects a black image, exits sleep, and sets display on; `unprepare()` turns it off, asserts reset low, and disables all rails.
- Risks: despite generic-looking structs, current logic is effectively specialized to dual-DSI use and touches `dsi[1]` mode flags in `on()`/`off()`; only one mode is currently described and DSC support is still marked TODO.
- Study notes: this is the most complex multi-link driver in the set, and the connector-to-current-mode lookup is the key integration point if more modes or compression states are added later.
