# Research: sources/bpf-next/drivers/gpu/drm/amd/include/dm_pp_interface.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/dm_pp_interface.h`
- Purpose: interface definitions between Display Manager and power-play/power-management code for display topology, clock requests, and performance-state constraints.
- Important symbols/configuration: `PP_MAX_CLOCK_LEVELS`, `MAX_NUM_DISPLAY`, `MAX_NUM_CLOCKS`; enums `amd_pp_display_config_type`, `PP_DAL_POWERLEVEL`, `amd_pp_clock_type`; structs `single_display_configuration`, `amd_pp_display_configuration`, `amd_pp_simple_clock_info`, `amd_pp_clock_info`, `amd_pp_clocks`, `pp_clock_levels_with_latency`, `pp_clock_levels_with_voltage`, `pp_display_clock_request`.
- Dependencies/integration: includes `dm_services_types.h` for fixed-width types and `bool`. This header is a cross-subsystem contract: display code describes active pipes/transmitters and minimum clocks, while PP/SMU code returns clock capabilities and latencies.
- Risks: many fields are policy-sensitive rather than self-describing. Units vary (`KHz`, `10KHz`, microseconds, raw bitmaps), so misuse is easy. `MAX_NUM_DISPLAY 32` and `PP_MAX_CLOCK_LEVELS 16` are baked into structure size, affecting callers that copy these structs across module boundaries.
- Study notes: `amd_pp_display_configuration` is the central payload; it combines topology, bandwidth, timing, and workaround hints like `line_time_in_us` and `invalid_vblank_time`. `amd_pp_clock_type` shows how later clock domains (`dcf`, `dpp`, `phy`) were appended without changing request structure shape.
