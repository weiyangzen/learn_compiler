# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_kms.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_kms.c`
- Purpose: top-level KMS glue for DRM mode_config setup, IRQ install/uninstall, deferred vblank enable/disable work, display VM creation, and lifecycle entry points used by the platform driver.
- Important symbols: `mode_config_funcs` / `_helper_funcs` wire atomic helpers; `msm_irq_install()` requests the KMS IRQ around backend pre/post hooks; `vblank_ctrl_queue_work()` defers backend vblank toggles onto `kms->wq`.
- Display VM: `msm_kms_init_vm()` chooses the IOMMU device (MDP or MDSS), creates a display MMU via `msm_iommu_disp_new()`, creates a kernel-managed GPUVM for scanout, and installs a fault handler that snapshots display state once per attach.
- Initialization flow: `msm_drm_kms_init()` removes conflicting framebuffers, initializes snapshot support, calls `priv->kms_init()`, runs backend `hw_init`, creates per-CRTC event kthreads, initializes vblank, installs IRQs, and resets mode_config.
- Uninit/shutdown: flushes pending vblank work before uninstalling IRQs, destroys event workers, tears down snapshot support, and calls backend destroy.
- Dependencies/integration: sits between DRM core and generation-specific display backends in `kms->funcs`, plus MDSS/IOMMU helpers.
- Risks/study notes: correctness depends on ordering around queued vblank work and IRQ uninstall; failure cleanup in `msm_drm_kms_init()` relies on caller-side higher-level teardown.
