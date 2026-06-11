# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hardwaremanager.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/hardwaremanager.c`
- Purpose: generic helper layer (`phm_*`) that wraps `hwmgr_func` callbacks and centralizes common policy glue.
- Important symbols/configuration: `PHM_FUNC_CHECK` enforces `hwmgr`/callback-table presence. Key flows include `phm_setup_asic`, `phm_enable_dynamic_state_management`, `phm_start_thermal_controller`, display config storage, clock queries, and thermal/controller teardown.
- Dependencies: depends heavily on `struct pp_hwmgr`, its `hwmgr_func` vtable, `smum_is_dpm_running()`, `amdgpu_passthrough()`, and platform capability flags such as `PHM_PlatformCaps_ThermalController`.
- Integration role: this is the common call layer used by `hwmgr.c` and `amd_powerplay.c` to access backend-specific methods with consistent guards and some shared state updates into `adev->pm.dpm.thermal`.
- Risks: behavior is inconsistent across helpers: some return `-EINVAL` when a callback is absent, others silently return `0`. `phm_store_dal_configuration_data()` returns `-EINVAL` if `store_cc6_data` is missing even after applying other display-related updates.
- Study notes: good file for understanding which operations are mandatory vs optional in the backend vtable. Thermal range propagation into `adev` happens here, not in ASIC-specific code.
