# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`
Purpose: collects shared SDMA support code for ring-to-instance lookup, CSA address calculation, RAS IRQ/error handling, firmware loading/parsing, debugfs/sysfs controls, shared-page-ring helpers, and per-engine soft reset. Important symbols are `amdgpu_sdma_get_instance_from_ring`, `amdgpu_sdma_get_csa_mc_addr`, `amdgpu_sdma_{ras_late_init,process_ras_data_cb,process_ecc_irq}`, `amdgpu_sdma_init_microcode`, debugfs/sysfs reset-mask helpers, `amdgpu_sdma_is_shared_inv_eng`, and `amdgpu_sdma_reset_engine`. Dependencies/integration: uses firmware header versions 1/2/3, PSP firmware accounting, RAS registration/dispatch, KFD ECC signaling, DRM scheduler queue stop/start, and per-instance function hooks for queue stop/start/reset. Risks/study notes: microcode loading has special duplicate-instance logic and IP-version exceptions, engine reset only restarts schedulers on success, and virtualization disables several features outright.
