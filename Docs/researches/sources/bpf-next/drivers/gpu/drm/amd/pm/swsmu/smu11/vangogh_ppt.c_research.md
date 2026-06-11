# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`
- Purpose: Vangogh-specific SMU11/APU policy layer. It binds Vangogh message/feature/table/workload mappings to the common SMU framework and implements APU-specific clock, metrics, power-profile, power-limit, watermark, GFXOFF, and overdrive behavior.
- Important symbols: static maps `vangogh_message_map`, `vangogh_feature_mask_map`, `vangogh_table_map`, `vangogh_workload_map`, `vangogh_throttler_map`; init/helpers like `vangogh_tables_init`, `vangogh_init_smc_tables`, `vangogh_is_dpm_running`; user-facing control paths such as `vangogh_common_emit_clk_levels`, `vangogh_set_performance_level`, `vangogh_od_edit_dpm_table`, `vangogh_read_sensor`, `vangogh_common_get_gpu_metrics`; registration via `vangogh_set_ppt_funcs`.
- Configuration and ABI details: multiple GPU metrics layouts are supported (`gpu_metrics_v2_2`, `v2_3`, `v2_4`) and selected by `smc_fw_version`/`smc_fw_if_version`; legacy vs new `SmuMetrics` structs are both handled; GFXOFF uses SMUIO register fields and SMU messages like `GetGfxOffStatus`, `LogGfxOffResidency`.
- Dependencies: relies on `smu_v11_0` common helpers for table allocation, IRQs, message control, boot values, generic power context, and some controls (`gfx_off_control`, `notify_memory_pool_location`, `set_driver_table_location`); depends on Vangogh-specific firmware interface headers and register headers.
- Integration role: fills a `pptable_funcs` instance with Vangogh overrides and common SMU11 callbacks, then installs maps and marks `smu->is_apu = true`. This is the ASIC binding layer the generic SMU core will call through.
- Risks: behavior changes heavily with firmware version thresholds; several profile setters ignore return values from helper calls in some branches; CPU clock/temperature arrays assume a core count discovered at runtime and copy fixed-width arrays from metrics; manual OD support is gated by `AMD_DPM_FORCED_LEVEL_MANUAL` and newer SBIOS/firmware for CPU clock limits.
- Study notes: compare `vangogh_emit_legacy_clk_levels` vs `vangogh_emit_clk_levels` and the four GPU metrics exporters to understand firmware evolution. `vangogh_set_performance_level` is the main policy translation point for sysfs DPM modes.
