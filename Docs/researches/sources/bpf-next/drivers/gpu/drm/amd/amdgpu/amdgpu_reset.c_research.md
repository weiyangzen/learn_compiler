# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reset.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reset.c`
Purpose: implements generic reset orchestration plus a special XGMI “reset on init” flow that suspends all devices in a hive, triggers resets in parallel, and restores hardware/KFD state. Important symbols are `amdgpu_reset_do_xgmi_reset_on_init`, the `xgmi_reset_on_init_handler`, `amdgpu_reset_{init,fini,prepare_hwcontext,perform_reset}`, reset-domain lifecycle helpers, `amdgpu_reset_get_desc`, and `amdgpu_reset_in_recovery`. Dependencies/integration: dispatches to ASIC-specific reset init/fini (`aldebaran`, `sienna_cichlid`, `smu_v13_0_10`), relies on `adev->reset_cntl->get_reset_handler`, reset-domain workqueues/semaphores, IP block suspend/reinit, and KFD bring-up helpers. Risks/study notes: `prepare_env`/`restore_env` are declared in the header but not implemented here, XGMI reset assumes multi-device lists and parallel work items are correctly initialized elsewhere, and restore only runs after `perform_reset` succeeds.
