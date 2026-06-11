# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/amdgpu_smu.c

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/amdgpu_smu.c`
- Core software-SMU orchestration layer for AMDGPU power management: it owns SMU lifecycle (`smu_early_init`/`sw_init`/`hw_init`/`late_init`, suspend/resume, reset), exports `swsmu_pm_funcs` to the rest of the driver, and delegates ASIC-specific behavior through `smu->ppt_funcs`.
- Important symbols are `smu_set_funcs()` for MP1 IP-version dispatch to per-ASIC backends, `smu_smc_hw_setup()` for firmware/table/feature bring-up, `smu_disable_dpms()` for teardown policy, `smu_restore_dpm_user_profile()` for restoring user overrides, and `smu_ip_funcs`/`smu_v11_0_ip_block`..`smu_v15_0_ip_block` for IP block registration.
- Dependencies are the generic AMDGPU core (`amdgpu.h`, PM state in `adev`), the shared SMU interface (`amdgpu_smu.h`, `smu_internal.h`), Linux workqueue/firmware/power/reboot facilities, and many per-ASIC ppt backends such as `navi10_ppt.h`, `arcturus_ppt.h`, `smu_v13_0_6_ppt.h`.
- Integration role is “glue plus policy”: it maps sysfs/DC/PP callbacks into backend function pointers, allocates VRAM/GTT buffers for SMU tables, tracks cached/user state, handles WBRF/STB/debugfs hooks, and coordinates feature enablement across suspend, reset, BACO, SR-IOV, SCPM, and APU/dGPU differences.
- Main risks are the large amount of state gating (`pm_enabled`, `dpm_enabled`, `in_suspend`, `in_s0ix`, `scpm_enabled`, reset mode), many IP-version special cases, ABI-sensitive custom PPTable upload/reset flow, and subtle power-gate bookkeeping via atomics and saved user profile state.
