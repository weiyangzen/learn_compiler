# Research: sources/bpf-next/drivers/gpu/drm/drm_fbdev_shmem.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_fbdev_shmem.c`
- Purpose: fbdev emulation backend for shmem-backed GEM buffers, using deferred I/O against a vmapped shmem buffer.
- Important symbols:
  - `drm_fbdev_shmem_fb_mmap()` routes mmap through `fb_deferred_io_mmap()` and applies write-combine page protection when `shmem->map_wc` is set.
  - `drm_fbdev_shmem_get_page()` returns backing pages from `shmem->pages[]` for deferred I/O.
  - `drm_fbdev_shmem_helper_fb_dirty()` forwards clip damage to framebuffer `dirty()` callback.
  - `drm_fbdev_shmem_driver_fbdev_probe()` allocates dumb buffer, vmaps it, fills `fb_info`, and enables deferred I/O.
- Dependencies: GEM shmem helper types, fb deferred I/O, DRM client dumb-buffer API, DRM fb helper core.
- Integration role: shared fbdev probe path for shmem GEM drivers; unlike DMA shadowing, it can use the mapped shmem buffer directly while still satisfying deferred-I/O page requirements.
- Risks:
  - `drm_fbdev_shmem_get_page()` depends on `shmem->pages[]` being populated and protected by an active vmap; stale assumptions here would break deferred I/O.
  - I/O-memory mappings are explicitly rejected.
  - `FBINFO_READS_FAST` is inverted relative to `map_wc`; cached mappings are treated as fast-to-read.
- Study notes: this backend is structurally similar to DMA/TTM but is the simplest deferred-I/O case because the framebuffer storage is already normal page-backed memory.
