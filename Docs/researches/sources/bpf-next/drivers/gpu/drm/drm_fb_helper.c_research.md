# Research: sources/bpf-next/drivers/gpu/drm/drm_fb_helper.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_fb_helper.c`
- Purpose: core fbdev-emulation helper for DRM, covering helper lifecycle, hotplug, suspend/resume, damage tracking, fbdev callbacks, color maps, panning, and initial framebuffer sizing/probing.
- Important configuration:
  - `drm_fbdev_emulation` module param gates most functionality.
  - `drm_fbdev_overalloc` scales allocated fbdev surface height.
  - `drm_leak_fbdev_smem` optionally exposes physical `smem_start`, explicitly marked unsafe/legacy.
- Important symbols:
  - Lifecycle: `drm_fb_helper_prepare()`, `drm_fb_helper_init()`, `drm_fb_helper_fini()`, `drm_fb_helper_unprepare()`.
  - Damage path: `drm_fb_helper_damage_*()`, `drm_fb_helper_deferred_io()`, worker `drm_fb_helper_damage_work()`, callback dispatch `drm_fb_helper_fb_dirty()`.
  - State restore and hotplug: `drm_fb_helper_restore_fbdev_mode_unlocked()`, `drm_fb_helper_initial_config()`, `drm_fb_helper_hotplug_event()`.
  - fbdev ops support: blanking, `setcmap`, `check_var`, `set_par`, `pan_display`, `ioctl(FBIO_WAITFORVSYNC)`, suspend wrappers.
  - Sizing: `drm_fb_helper_find_sizes()` derives format, surface dimensions, and visible fb dimensions from active modesets/connectors.
- Dependencies: fbdev core, DRM client/modeset APIs, atomic and legacy modesetting paths, damage helpers, vblank waiting, connector iteration, gamma LUT blob properties.
- Integration role: central bridge between DRM KMS objects and legacy fbdev userspace/fbcon. Driver-specific fbdev implementations plug in via `drm_driver.fbdev_probe()` and `drm_fb_helper_funcs`.
- Risks:
  - Multiple locking domains interact: `fb_helper->lock`, `client.modeset_mutex`, global modeset locks, console lock, internal master acquire/release.
  - Hotplug restore deliberately races in forced paths to preserve legacy behavior.
  - Deferred setup and delayed hotplug flags require careful sequencing around early boot/hotplug.
  - `check_var()` explicitly rejects most format changes; fbdev userspace assumptions beyond geometry/panning are not honored.
- Study notes: this file is the policy-heavy fbdev emulation core; DMA/shmem/TTM backends below mainly provide storage/probe details and reuse this machinery.
