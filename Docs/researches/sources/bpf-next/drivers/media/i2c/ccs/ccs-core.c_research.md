# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-core.c

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-core.c`
- Main driver body for MIPI CCS / SMIA / SMIA++ sensors: probes hardware, reads capability registers, loads optional static-data firmware, builds the V4L2/media graph, exposes controls, and manages power/streaming.
- Important symbols: `ccs_module_idents` maps known modules to names and optional quirks; `ccs_limit_offsets` + `ccs_read_all_limits()` materialize the generated `ccs_limits[]` table into per-sensor cached capability storage; `ccs_csi_data_formats[]` is the media-bus format catalogue; `ccs_probe()` and `ccs_remove()` are the lifecycle entry points.
- Runtime configuration flows through `ccs_get_hwconfig()` (fwnode endpoint, bus type, lane count, link frequencies, external clock), `ccs_identify_module()` (module/sensor IDs), `ccs_get_mbus_formats()` (supported bus codes + valid link-frequency masks), and PLL helpers (`ccs_pll_try/update/configure()`).
- V4L2 integration is split into internal subdevs (`src`, optional `scaler`, `binner`, `pixel_array`) with pad/state propagation helpers (`ccs_propagate`, `ccs_set_format`, `ccs_set_selection`), control setup (`ccs_init_controls`, `ccs_init_late_controls`), and stream ops (`ccs_enable_streams`, `ccs_disable_streams`, `ccs_pre_streamon`, `ccs_post_streamoff`).
- Static data and quirks are first-class inputs: firmware is parsed by `ccs_data_parse()`, manufacturer registers are replayed by `ccs_write_msr_regs()`, and sensor-specific callbacks are injected via `ccs_call_quirk(...)` at power-on, limits, init, and stream transitions.
- Risks/study notes: `ccs_enable_streams()` writes `MODE_SELECT` but ignores the return value and always reports success; `ccs_cleanup()` calls `v4l2_subdev_cleanup(&sensor->ssds[2].sd)` inside a loop instead of using `i`; `ident_show()` adds `+ 1` to `sysfs_emit()`’s return length; `V4L2_CID_CCS_LUMINANCE_CORRECTION_LEVEL` is created as `BOOLEAN` despite a `0..255` range; `ccs_enum_mbus_code()` logs via `dev_err()` for what looks like debug tracing.
