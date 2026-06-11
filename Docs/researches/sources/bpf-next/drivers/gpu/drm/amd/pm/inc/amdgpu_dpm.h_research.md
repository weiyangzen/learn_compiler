# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm.h

Source group: `group-001581-cfb63d7282f0`
Grouped report: `Docs/researches/groups/group-001581-cfb63d7282f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm.h`
This is the main public PM/DPM interface header for the AMDGPU PM subsystem. It defines the core state structs used by the driver and declares the backend API that `amdgpu_pm.c` and other modules call.

Important symbols/configuration:
- Core runtime state: `struct amdgpu_ps`, `struct amdgpu_dpm`, `struct amdgpu_pm`, `struct amdgpu_dpm_thermal`, `struct amdgpu_dpm_dynamic_state`, `struct amdgpu_dpm_fan`.
- Capability/config enums: `gfx_change_state`, `amdgpu_int_thermal_type`, `amdgpu_runpm_mode`, `ip_power_state`.
- Overdrive feature bits: `OD_OPS_SUPPORT_*` flags back the `gpu_od` visibility logic in `amdgpu_pm.c`.
- Large prototype surface exposes sensor reads, clock/power tuning, PP table/profile control, fan control, PM metrics, reset paths, display clock coordination, policy management, temp metrics, and debugfs helpers.

Dependencies and integration:
- This is the contract between generic PM frontends and ASIC/SMU-specific implementations elsewhere in the tree.
- `struct amdgpu_pm` embeds Linux synchronization/list primitives and accumulates user-visible PM state such as `pm_attr_list`, `od_kobj_list`, `pp_force_state_enabled`, `stable_pstate_ctx`, and `od_feature_mask`.
- Backend functions generally use `-EOPNOTSUPP` to signal feature absence; the frontend relies on that heavily for visibility decisions.

Risks:
- The header is a broad coupling point: changing struct layout or semantics affects multiple PM backends and UI layers.
- Units are mixed across fields and APIs (MHz, 10 kHz, mV, millidegrees, watts/microwatts), so callers must convert carefully.
- Many structs carry raw pointers (`ps_priv`, tables, firmware/BO pointers), so lifetime ownership is external and implicit.

Study notes:
- Start with `struct amdgpu_pm` and `struct amdgpu_dpm`; they explain most state touched by `amdgpu_pm.c`.
- Then group prototypes by function family: sensors, overdrive, fan, power limits, metrics, reset/policy/display integration.
