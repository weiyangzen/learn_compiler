# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-newvision-nv3051d.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-newvision-nv3051d.c`
- Purpose: MIPI-DSI driver for NV3051D-based handheld-console panels, with per-device mode sets and DSI flags selected from DT.
- Important symbols: `nv3051d_panel_info` carries multiple display modes, bus flags, and `mode_flags`; `panel_nv3051d_init_sequence()` is the large undocumented vendor register stream shared across supported compatibles.
- Configuration/integration: compatibles map to different mode tables (`rg351v`, `rg353p`, `rk2023`), including a 120/100/60 Hz trio for RG35x-class devices; the driver uses regulator `"vdd"`, optional reset GPIO, and DT backlight.
- Runtime flow: `prepare()` enables power, pulses reset, runs the init sequence, exits sleep, waits 200 ms, and sets display on; `unprepare()` sends display-off, sleep-in, asserts reset, and disables power; `shutdown()` calls unprepare then disable before detach/remove.
- Risks: `panel_nv3051d_init_sequence()` always returns 0 and never propagates `dsi_ctx.accum_err`, so vendor-command failures can be silently ignored until later DCS commands fail; shutdown/remove ordering is also atypical.
- Study notes: this driver is a good reference for “same controller, different product timing/link policy via panel-info struct” without changing the init blob.
