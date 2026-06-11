# Research: sources/bpf-next/drivers/gpu/drm/sysfb/corebootdrm.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/corebootdrm.c`
Purpose: DRM driver that exposes a coreboot-provided linear framebuffer as a simple atomic KMS device.

- Important symbols: parser helpers validate `lb_framebuffer` format, size, pitch, address, and orientation; `struct corebootdrm_device` embeds `drm_sysfb_device` plus single-plane pipeline objects; `corebootdrm_mode_config_init()` builds fixed-mode primary-plane/CRTC/encoder/connector stack using sysfb helper macros; `corebootdrm_probe()` validates firmware data, acquires aperture/memory, maps WC framebuffer memory, registers DRM device, and starts a client.
- Dependencies: coreboot table types, aperture helpers, sysfb helper library, DRM shmem/fbdev helpers, platform resources.
- Integration role: one of several thin firmware-framebuffer wrappers built on `drm_sysfb_device`.
- Risks/study notes: framebuffer memory-region acquisition failure is downgraded to warning and probing continues with the raw resource; only one fixed mode is exposed, so all mode validation is intentionally narrow.
