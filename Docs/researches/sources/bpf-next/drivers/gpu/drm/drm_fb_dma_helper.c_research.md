# Research: sources/bpf-next/drivers/gpu/drm/drm_fb_dma_helper.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_fb_dma_helper.c`
- Purpose: helper layer for DRM framebuffers backed by DMA GEM objects, mainly for plane scanout address calculation, non-coherent cache syncing, and panic-time scanout access.
- Important symbols:
  - `drm_fb_dma_get_gem_obj()` fetches plane GEM storage via `drm_gem_fb_get_obj()` and casts to `drm_gem_dma_object`.
  - `drm_fb_dma_get_gem_addr()` computes bus address from framebuffer offsets, plane subsampling, source crop (`state->src_x/src_y`), and block geometry from `drm_format_info_*`.
  - `drm_fb_dma_sync_non_coherent()` iterates damaged rectangles and calls `dma_sync_single_for_device()` for non-coherent DMA mappings.
  - `drm_fb_dma_get_scanout_buffer()` exposes a panic handler scanout buffer only for linear, CPU-accessible, already-vmapped primary-plane DMA buffers.
- Dependencies: DRM framebuffer/GEM DMA helpers, plane state damage iteration, Linux DMA mapping API, panic scanout ABI.
- Integration role: used by DMA-backed DRM drivers for normal plane update paths and panic rendering paths without duplicating address math or cache-maintenance logic.
- Risks:
  - `drm_fb_dma_sync_non_coherent()` dereferences `dma_obj` without a visible null check after `drm_fb_dma_get_gem_obj()`.
  - Damage sync ignores `clip.x1/x2` and flushes full scanlines, which is safe but potentially expensive.
  - Panic scanout only works if the driver mapped the primary plane before panic; helper intentionally avoids `vmap()` in panic context.
- Study notes: address calculation is format-aware at block granularity, not plain pixel byte offset; subsampled planes use `hsub/vsub` only for planes `> 0`.
