# Research: sources/bpf-next/drivers/gpu/drm/drm_fbdev_ttm.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_fbdev_ttm.c`
- Purpose: fbdev emulation backend for TTM-backed dumb buffers using a shadow system-memory buffer plus deferred I/O and blit-on-dirty.
- Important symbols:
  - `drm_fbdev_ttm_damage_blit_real()` mirrors the DMA shadow blitter, including sub-byte pixel packing.
  - `drm_fbdev_ttm_damage_blit()` transiently maps the client buffer locally with `drm_client_buffer_vmap_local()` under `fb_helper->lock`.
  - `drm_fbdev_ttm_helper_fb_dirty()` blits from shadow buffer, then optionally calls framebuffer `dirty()`.
  - `drm_fbdev_ttm_driver_fbdev_probe()` allocates dumb buffer plus `vzalloc()` shadow buffer and enables deferred I/O.
- Dependencies: DRM client buffer APIs, TTM-backed dumb-buffer implementations behind `drm_fbdev_ttm.h`, fb helper/deferred I/O, `iosys_map`.
- Integration role: shared fbdev backend for TTM drivers where backing storage may move, so dirty flushes must pin/map the BO for each blit rather than holding a permanent CPU mapping.
- Risks:
  - Dirty flush path depends on successful local vmap each time; transient mapping failures surface as dirty failures.
  - Comment notes serialization is only against fbdev modeset operations via `fb_helper->lock`; broader BO movement assumptions are delegated to reservation handling inside buffer mapping.
  - Shadow buffer doubles memory use.
- Study notes: compared with DMA/shmem, TTM here treats the real scanout BO as less stable/less directly CPU-friendly, so shadowing is mandatory.
