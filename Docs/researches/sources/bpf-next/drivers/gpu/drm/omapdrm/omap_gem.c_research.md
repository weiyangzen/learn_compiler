# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem.c`
- Purpose: core OMAP DRM GEM implementation for buffer creation, mmap fault handling, page attachment, DMA/cache sync, TILER/DMM pinning, PRIME scatter-gather export support, debugfs description, and lifecycle management.
- Important symbols: `struct omap_gem_object` extends `drm_gem_object` with `flags`, tiled geometry (`width/height`), `roll`, `lock`, `dma_addr`, `pin_cnt`, `sgt`, `block`, `pages`, `dma_addrs`, `vaddr`; internal flags `OMAP_BO_MEM_DMA_API`, `OMAP_BO_MEM_SHMEM`, `OMAP_BO_MEM_DMABUF`; `omap_gem_object_funcs` wires `.free/.export/.mmap/.vm_ops`.
- Key logic: buffer backing is chosen in `omap_gem_new()` from flags and `priv->has_dmm`; contiguous scanout may use `dma_alloc_wc`, other objects are shmem-backed, tiled buffers are always shmem-backed and remapped through TILER. `omap_gem_fault()` dispatches to 1D vs 2D handlers, with 2D faults using per-format `usergart` scratch mappings.
- Dependencies: DRM GEM/VMA/PRIME helpers, Linux DMA mapping, shmem, SG tables, vm fault APIs, and OMAP-specific DMM/TILER helpers such as `tiler_reserve_*`, `tiler_pin`, `tiler_ssptr`, `tiler_stride`.
- Integration role: this is the memory-management backbone used by dumb buffers, framebuffer pinning, PRIME import/export, fbdev rolling, resume re-pin, and userspace mmap paths.
- Risks: complicated cache-coherency model for cached shmem pages depends on `dma_addrs[] == 0` meaning CPU ownership; `omap_gem_unpin_locked()` frees `sgt` on last unpin for non-contiguous objects, so callers must respect pin/sg lifetime; `omap_gem_init()` leaks reserved TILER blocks on early failure paths visible here; several comments note incomplete dynamic page detach semantics.
- Study notes: trace `omap_gem_pin()`/`omap_gem_unpin()` and `omap_gem_get_sg()` together; tiled mmap behavior is unusual because userspace sees a synthesized page-aligned “usergart” view rather than direct physical layout.
