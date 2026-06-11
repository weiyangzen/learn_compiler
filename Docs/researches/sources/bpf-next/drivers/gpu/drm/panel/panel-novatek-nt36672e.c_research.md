# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36672e.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36672e.c`
- Purpose: Single-panel NT36672E DRM driver for a 1080x2408 60 Hz DSI panel with a hard-coded page-switched initialization sequence.
- Important symbols/config: `struct panel_desc` carries mode and init callback; `nt36672e_switch_page()` and `nt36672e_enable_reload_cmds()` abstract the page/reload protocol; regulator set is fixed to `vddi`, `avdd`, `avee`.
- Dependencies/integration: Uses bulk regulators with load hints, reset GPIO, external backlight from DT, and plain DRM panel prepare/unprepare/get_modes hooks.
- Risks: `nt36672e_off()` clears `MIPI_DSI_MODE_LPM` while `nt36672e_on()` sets it, so command-mode assumptions differ between bring-up and shutdown; the init script is vendor-style magic and likely panel-specific despite the generic compatible.
- Study notes: `nt36672e_panel_probe()` loads the descriptor from DT match data and configures DSI lanes/format/flags from it. `prepare_prev_first` is enabled, so bridge/panel sequencing is intentionally ordered before predecessor components.
