# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_drv.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_drv.c`
- Purpose: main V3D DRM/platform driver: ioctl table, per-file setup, probe/remove, clocks/resets/MMIO, DMA mask, GEM/IRQ/sysfs bring-up.
- Key symbols: `v3d_get_param_ioctl`, `v3d_open/postclose`, `v3d_show_fdinfo`, `v3d_platform_drm_probe/remove`, `v3d_idle_sms`, `v3d_power_off_sms`, `v3d_drm_driver`.
- Dependencies/integration: binds multiple subsystems (`gem`, `irq`, `perfmon`, scheduler, MMU) and exposes many ioctls from unseen submit/perf code.
- Risks: probe path has many resource dependencies and mixed reset strategies; comments note incomplete GMP isolation, so some submit ioctls still require `DRM_AUTH`.
