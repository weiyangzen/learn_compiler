# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_pp_smu.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_pp_smu.c`
- Purpose: Adapter layer from DC/DM display power requirements to amdgpu PM/SMU/DPM APIs.
- Important symbols/config: `dm_pp_apply_display_requirements()` populates `adev->pm.pm_display_cfg`; clock type conversion helpers (`dc_to_pp_clock_type()`, `pp_to_dc_powerlevel_state()`); clock query wrappers with fallback defaults; per-generation SMU vtables assembled by `dm_pp_get_funcs()`.
- Dependencies/integration: Connects DC context to amdgpu power-management entry points such as `amdgpu_dpm_get_clock_by_type*`, watermark programming, display clock voltage requests, and active display count updates.
- Risks/study notes: Many APIs silently treat `-EOPNOTSUPP` as non-fatal; unit conversions are mixed between 10 kHz, kHz, and MHz; functionality is split by `dce_version` into RV/NV/RN function tables, so feature availability is generation-dependent and sparse.
