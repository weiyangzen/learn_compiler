# Research: sources/bpf-next/drivers/gpu/drm/gma500/fbdev.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/fbdev.c`
Purpose: fbdev emulation backend on top of DRM client/fb-helper and stolen-memory GEM buffers. Important symbols: custom mmap fault path `psb_fbdev_vm_fault`, fb ops with `fb_destroy`, and `psb_fbdev_driver_fbdev_probe()` that allocates a stolen GEM object, falls back from 32bpp to 16bpp on `-EBUSY`, creates a `drm_client_buffer`, and maps stolen VRAM directly into `fb_info`. Dependencies/integration: compiled only with `CONFIG_DRM_FBDEV_EMULATION`; depends on `psb_gem_create` and device stolen-memory bookkeeping. Risks/study notes: vm fault inserts the whole VMA range from the triggering fault, not just one page; buffer uses stolen memory only, so console availability depends on stolen-space pressure.
