# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_drv.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_drv.c`
- Purpose: core MSM DRM driver entry point: device init/uninit, component binding, per-file context setup, IOCTL dispatch, module params, and registration of display/GPU subdrivers.
- Important symbols: `msm_drm_init()/msm_drm_uninit()`, `msm_open()/msm_postclose()`, `msm_context_vm()`, all `msm_ioctl_*` handlers, `msm_driver/msm_kms_driver/msm_gpu_driver`, `add_mdp_components()`, `add_gpu_components()`, `msm_drv_probe()`, `msm_gpu_probe()`, and module init/exit registration.
- Dependencies: DRM core, GEM helpers, submitqueue/GPU/KMS subsystems, OF graph/component framework, runtime DMA mask setup, and many helper modules declared in `msm_drv.h`.
- Integration role: top-level composition layer tying together KMS, GPU, memory management, and UAPI. It supports combined DRM device mode and split GPU/KMS mode via `separate_gpu_kms`.
- Risks: lazy GPU loading means some IOCTLs fail with `-ENXIO` until a client opens the device. Component discovery is intentionally broad and only adds the first matching GPU node. Metadata UAPI is capped at 128 bytes and depends on object locking discipline.
- Study notes: for UAPI research, focus on `msm_ioctl_gem_info`, `wait_fence`, submitqueue ioctls, and version comments. For platform bring-up, focus on component matching and `msm_disp_drv_should_bind()` policy.
