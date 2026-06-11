# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/amdgpu_dpm.c

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/amdgpu_dpm.c`
- Purpose: main PM/DPM façade for AMDGPU. Almost every function is a wrapper that validates capability, serializes on `adev->pm.mutex`, and delegates to either `adev->powerplay.pp_funcs` or SW-SMU helpers.
- Important symbols/configuration:
  - `amdgpu_dpm_enable_bapm` and `amdgpu_dpm_is_legacy_dpm` macros encode common delegation shortcuts.
  - `amdgpu_dpm_set_powergating_by_smu()` is a key stateful helper: it maps IP block types to SMU power-gating calls and updates `adev->pm.pwr_state[]`.
  - `amdgpu_dpm_compute_clocks()` is central: updates display bandwidth, waits for ready rings to drain, then calls `pm_compute_clocks`.
  - Reset and low-power entry points include BACO, mode1/mode2 reset, link reset, SDMA/VCN reset, gfxoff metrics, ECC info, PM policy, power profiles, thermal/power limits, and many sysfs/debugfs-facing helpers.
  - Legacy exceptions remain for SI-family UVD/VCE handling and for non-SW-SMU overdrive paths.
- Dependencies:
  - Internal AMDGPU headers: `amdgpu.h`, `amdgpu_dpm.h`, `amdgpu_smu.h`, `hwmgr.h`, display/i2c/ATOM helpers.
  - Kernel APIs: `mutex_lock`, `atomic_read/set`, `atomic64_read`, `msleep`, `power_supply_is_system_supplied`, `seq_file`, error codes.
  - Runtime contract with `struct amd_pm_funcs` and `struct smu_context`.
- Integration role: this file is the stable PM service layer used by the rest of the driver. It isolates callers from whether power management is implemented by legacy PowerPlay, PP hwmgr, or modern SMU backends.
- Risks:
  - Error handling is intentionally inconsistent by operation: some unsupported paths return `0`, others `-EOPNOTSUPP`, `-ENOENT`, or `-EINVAL`; callers must know each function’s contract.
  - Many functions assume `adev->powerplay.pp_funcs` exists before dereferencing subfields; initialization ordering must guarantee that.
  - `amdgpu_dpm_set_powergating_by_smu()` special-cases VCN multi-instance state caching; shared `pwr_state[AMD_IP_BLOCK_TYPE_VCN]` may hide per-instance nuance.
  - UMD profile transitions in `amdgpu_dpm_force_performance_level()` manipulate GFX gating around profile-mode entry/exit; failures must keep those transitions balanced.
- Study notes:
  - The dominant pattern is: capability check, optional virtualization/APU guard, `pm.mutex`, backend call, unlock.
  - This file cleanly exposes the architectural split between legacy DPM (`pp_handle == adev`) and software SMU (`is_support_sw_smu()`).
  - `guard(mutex)` appears once in `amdgpu_dpm_set_soft_freq_range()`, while most other functions use explicit lock/unlock.
