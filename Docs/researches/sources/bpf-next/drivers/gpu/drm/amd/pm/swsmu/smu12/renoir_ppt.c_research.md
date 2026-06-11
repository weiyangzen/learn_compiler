# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.c

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.c`
- Purpose: Renoir-specific SMU12/APU policy implementation. It defines Renoir message/clock/table/workload mappings and implements DPM tables, sensors, watermarks, profile modes, fine-grained gfx overdrive, and GPU metrics export.
- Important symbols: `renoir_message_map`, `renoir_clk_map`, `renoir_table_map`, `renoir_workload_map`, `renoir_throttler_map`; init paths `renoir_init_smc_tables`, `renoir_set_fine_grain_gfx_freq_parameters`; policy/control functions `renoir_get_dpm_ultimate_freq`, `renoir_emit_clk_levels`, `renoir_force_clk_levels`, `renoir_set_performance_level`, `renoir_od_edit_dpm_table`, `renoir_read_sensor`, `renoir_get_gpu_metrics`; registration via `renoir_set_ppt_funcs`.
- Configuration and hardware coupling: clock behavior mixes firmware queries (`GetMinGfxclkFrequency`, `GetMaxGfxclkFrequency`) with table-derived levels; UMD pstate constants from `renoir_ppt.h` are used for profile modes; `renoir_get_smu_metrics_data` has IP-version and firmware-version dependent power-unit handling.
- Dependencies: uses shared SMU12 helpers from `smu_v12_0.c`, generic SMU common helpers, and SMU12 driver/firmware headers for `DpmClocks_t`, `SmuMetrics_t`, and message IDs.
- Integration role: installs a Renoir `pptable_funcs` implementation and maps, marking the device as an APU and selecting `SMU12_DRIVER_IF_VERSION`.
- Risks: several paths assume APU-specific behavior such as “all features enabled” because feature-mask export was absent; some helper calls in profile-setting code ignore return values; `renior_set_dpm_profile_freq` is misspelled and only loosely coordinated with caller logic; sensor values rely on subtle unit conversions.
- Study notes: `renoir_get_dpm_clk_limited` and `renoir_get_dpm_ultimate_freq` are the clock-model core. `renoir_get_smu_metrics_data` is the best place to understand exported telemetry semantics for Renoir.
