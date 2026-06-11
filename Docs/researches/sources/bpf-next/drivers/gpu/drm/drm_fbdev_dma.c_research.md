# Research: sources/bpf-next/drivers/gpu/drm/drm_fbdev_dma.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_fbdev_dma.c`
- Purpose: fbdev emulation backend for DMA-backed DRM dumb buffers, with either direct DMA memory exposure or a shadow-buffer path when dirty tracking/deferred I/O is needed.
- Important symbols:
  - `drm_fbdev_dma_fb_ops` and `drm_fbdev_dma_shadowed_fb_ops` define fbdev file operations.
  - `drm_fbdev_dma_damage_blit_real()` copies clip rectangles from shadow/system buffer into mapped DMA buffer, including sub-byte format packing cases.
  - `drm_fbdev_dma_helper_fb_dirty()` optionally blits damage first, then calls `fb->funcs->dirty()`.
  - `drm_fbdev_dma_driver_fbdev_probe()` allocates dumb client buffer, vmaps it, wires helper state, and chooses direct vs shadowed tail setup.
- Dependencies: DRM fb helper, DRM client dumb-buffer API, GEM DMA objects, `iosys_map`, fb deferred I/O helpers, module refcounting through driver `fops->owner`.
- Integration role: default fbdev probe implementation for drivers using `drm_gem_dma_helper`; lets them delegate fbdev setup to a shared backend.
- Risks:
  - Direct path exposes mapped DMA memory through `screen_buffer`; code warns out on I/O memory mappings and expects regular CPU-accessible memory.
  - Shadowed path duplicates content and relies on damage flushing correctness for display coherence.
  - Cleanup paths assume `fb_helper->dev` still valid and must balance vmap/vunmap and buffer lifecycle precisely.
- Study notes: direct tail is favored when framebuffer has no `dirty` callback; if `dirty` exists, the backend uses a shadow buffer because deferred I/O needs page-backed system memory.
