# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.c

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.c`
Purpose: main Vega12 PowerPlay hardware-manager implementation. It allocates `struct vega12_hwmgr`, initializes SMU feature metadata, uploads the SMU PPTable, builds runtime DPM tables, mediates clocks/thermal/fan/power-gating/sysfs sensor requests, and publishes the `pp_hwmgr_func` vtable via `vega12_hwmgr_init()`.

Important symbols/configuration:
- Static PCIe helpers: `smnPCIE_LC_SPEED_CNTL`, `smnPCIE_LC_LINK_WIDTH_CNTL`, `link_width[]`, `link_speed[]`.
- Initialization path: `vega12_hwmgr_backend_init()`, `vega12_init_dpm_defaults()`, `vega12_enable_dpm_tasks()`, `vega12_init_smc_table()`, `vega12_setup_default_dpm_tables()`.
- Capability/registry defaults: `vega12_set_default_registry_data()` and `vega12_set_features_platform_caps()`.
- DPM programming: `vega12_upload_dpm_min_level()`, `vega12_upload_dpm_max_level()`, `vega12_force_clock_level()`, `vega12_apply_clocks_adjust_rules()`.
- Telemetry/sensors: `vega12_get_metrics_table()`, `vega12_read_sensor()`, `vega12_get_gpu_metrics()`.
- Integration vtable: `static const struct pp_hwmgr_func vega12_hwmgr_funcs`.

Dependencies:
- Strongly coupled to SMU messaging/table APIs: `smum_send_msg_to_smc*`, `smum_smc_table_manager`, `vega12_enable_smc_features`, `vega12_get_enabled_smc_features`.
- Consumes VBIOS/PPT data from `pp_atomfwctrl_*` and `struct phm_ppt_v3_information`.
- Relies on thermal/fan/BACO helpers from `vega12_thermal.*`, `vega12_baco.h`, IRQ helpers, and register macros from `vega12_inc.h`.

Integration role:
- This is the runtime policy layer between generic powerplay (`pp_hwmgr`) and Vega12-specific SMU firmware.
- It translates driver policy/display constraints/sysfs requests into SMU commands and cached DPM state.

Risks:
- Several stubs return success without behavior: `vega12_set_private_data_based_on_pptable()`, `vega12_odn_initialize_default_settings()`, `vega12_patch_boot_state()`, `vega12_get_performance_level()`, clock-with-voltage query, DAL power level.
- `vega12_populate_umdpstate_clocks()` indexes `dpm_levels[count]` for peak clocks, which looks off-by-one.
- `vega12_force_clock_level()` validates `PP_SOCCLK`/`PP_DCEFCLK` masks but not `PP_SCLK`/`PP_MCLK` bounds.
- Metrics cache is only 1 ms; callers relying on fresher values must bypass cache explicitly.

Study notes:
- Read as a sequence: backend init -> SMU feature mask setup -> PPTable upload -> SMU enable -> default DPM table construction.
- The code stores frequencies in mixed units; many SMU replies are MHz-like values later multiplied by `100` or `1000`.
- Sysfs-visible behavior is concentrated in `read_sensor`, `emit_clock_levels`, `get_ppfeature_status`, and forced-level handlers.
