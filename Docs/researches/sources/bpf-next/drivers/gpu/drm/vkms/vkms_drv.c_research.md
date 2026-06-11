# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_drv.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_drv.c`
- Purpose: VKMS module entry point and top-level DRM device lifecycle.
- Important symbols: module params `enable_cursor`, `enable_writeback`, `enable_overlay`, `enable_plane_pipeline`, `create_default_dev`; `vkms_create()` instantiates a faux-backed DRM device from a `vkms_config`; `vkms_destroy()` tears it down; `vkms_atomic_commit_tail()` flushes composer work after atomic commits.
- Dependencies: faux device support, DRM GEM/shmem/fbdev helpers, mode config, vblank, configfs registration, and `vkms_output_init()` from outside this subset.
- Integration role: ties together config, mode-setting init, debugfs, driver registration, and optional automatic creation of a default VKMS device at module load.
- Risks: `vkms_atomic_check()` divides by `sizeof(struct drm_color_lut *)`, which is visibly suspicious for a LUT byte-length check; configfs is registered before default-device creation, so init failures after that point rely on module-exit cleanup paths.
- Study notes: `vkms_create()` stores the created `vkms_device` back into `config->dev`, making the config object both a construction spec and a handle for later destruction.
