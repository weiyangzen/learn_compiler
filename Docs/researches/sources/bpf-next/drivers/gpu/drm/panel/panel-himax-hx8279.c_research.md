# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx8279.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx8279.c`
- Purpose: configurable driver for HX8279-based panels, supporting rich per-panel DriverIC configuration, optional dual-DSI topology, and safer-than-usual validation of panel descriptor data before programming registers.
- Important symbols/config: `struct hx8279_panel_desc` models nearly the whole controller programming space: voltages, GOA mux/timing/config, analog gamma, digital gamma, MIPI timing, engineer-page tuning, and display modes. Helpers like `hx8279_set_module_config()`, `hx8279_set_gmux()`, `hx8279_set_analog_gamma()`, `hx8279_set_goa_cfg()`, `hx8279_set_mipi_cfg()`, and `hx8279_set_digital_gamma()` each program one page. `hx8279_check_*()` routines validate plausible voltages, GOA fields, and monotonic digital gamma.
- Dependencies/integration: DRM panel + MIPI-DSI, regulator bulk for `vdd`/`iovcc`, enable/reset GPIOs, DT backlight, OF graph discovery of a second DSI host on port 1, and per-compatible descriptors for `aoly,sl101pm1794fog-v15` and `startek,kd070fhfid078`.
- Risks: there are visible implementation hazards in the current source. `hx8279_set_goa_timing()` writes `goa_odd_timing` into both odd and even register blocks instead of using `goa_even_timing` for the second loop. `hx8279_set_digital_gamma()` reuses the same loop variable for outer and inner loops, which likely breaks the intended positive/negative page programming pass. GOA bitfield writes in `hx8279_set_goa_cfg()` also appear inconsistent between `*_LEAD` and `*_DUMMY` masks.
- Study notes: this file is closer to a mini DriverIC framework than a one-off panel driver. The most valuable parts are the descriptor schema, the validation logic that tries to prevent unsafe panel programming, and the dual-DSI probe path that registers and attaches a secondary DSI device when the graph indicates split-panel wiring.
