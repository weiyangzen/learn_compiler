# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.c

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.c`
- Purpose: SMU15.0.8 backend for a newer, more telemetry-heavy device class. It builds a synthetic driver PPT from static metrics, manages cached runtime/system metrics, exposes custom GPU/baseboard temp metrics, implements PMFW power/DPM controls, and registers MP1 interrupt handling.
- Important symbols/config:
  - Static maps: `smu_v15_0_8_message_map`, `smu_v15_0_8_clk_map`, `smu_v15_0_8_feature_mask_map`, `smu_v15_0_8_table_map`.
  - Table/bootstrap: `smu_v15_0_8_tables_init()`, `smu_v15_0_8_set_driver_pptable()`, `smu_v15_0_8_set_default_dpm_table()`, `smu_v15_0_8_set_dpm_table()`.
  - Metrics paths: `smu_v15_0_8_get_metrics_table_internal()`, `smu_v15_0_8_get_system_metrics_table()`, `smu_v15_0_8_get_gpu_metrics()`, `smu_v15_0_8_get_pm_metrics()`, `smu_v15_0_8_get_temp_metrics()`.
  - Control paths: `smu_v15_0_8_set_power_limit()/get_ppt_limit()`, `smu_v15_0_8_set_soft_freq_limited_range()`, `smu_v15_0_8_od_edit_dpm_table()`, `smu_v15_0_8_mode2_reset()`, `smu_v15_0_8_register_irq_handler()`.
  - Entry point: `smu_v15_0_8_set_ppt_funcs()`, which also installs `smu_temp.temp_funcs`.
- Dependencies:
  - Builds on the shared SMU15 helpers plus 15.0.8-specific PMFW/driver-if headers, MP1 regs, XGMI helpers, FRU support, UID infrastructure, and table-cache helpers.
  - Depends on `driver_table` VRAM copies and HDP invalidation for metrics transfer.
- Integration role:
  - This backend is more self-contained than 15.0.0: it fabricates `PPTable_t` values from firmware metrics instead of parsing a conventional PPT blob, and it adds extra exported metrics streams for board temperatures and PMFW metrics.
- Risks:
  - `smu_v15_0_8_setup_pptable()` is a placeholder with a `TODO`; `thermal_controller_type` is forced to `0` and conventional PPT acquisition is absent.
  - `smu_v15_0_8_get_enabled_mask()` comment mentions 128-bit features, but the implementation requests only two out args and converts only the default-width subset.
  - `mid_mask` is initialized from `adev->aid_mask`, not a distinct MID mask, which may be intentional or a visible bug.
  - `smu_v15_0_8_fini_smc_tables()` delegates to `smu_v15_0_fini_smc_tables()`, so lifetime assumptions depend on the shared free logic.
- Study notes:
  - Key idea: “PPT from static metrics, live telemetry from metrics tables.” That pattern explains much of the file structure.
  - The Q10 fixed-point helpers (`SMUQ10_*`) are central to unit conversion and worth tracking through every sensor/metrics path.
