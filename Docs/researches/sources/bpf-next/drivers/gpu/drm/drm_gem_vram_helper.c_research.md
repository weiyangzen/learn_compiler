# Research: sources/bpf-next/drivers/gpu/drm/drm_gem_vram_helper.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gem_vram_helper.c`
- Purpose: full GEM backend and memory manager for dedicated VRAM, built on TTM, with dumb-buffer support, framebuffer plane pinning, debugfs, and managed `drm_vram_mm` device integration.
- Important symbols/configuration: object lifecycle (`drm_gem_vram_create()`, `put()`, `offset()`, `vmap()`/`vunmap()`), placement setup via `drm_gem_vram_placement()`, dumb-buffer helper `drm_gem_vram_fill_create_dumb()`, plane hooks `drm_gem_vram_plane_helper_prepare_fb()` / `cleanup_fb()`, managed init `drmm_vram_helper_init()`, mode validation `drm_vram_helper_mode_valid()`, and TTM device funcs in `bo_driver`.
- Dependencies: GEM core, framebuffer and atomic GEM helpers, TTM range manager/device/TT objects, debugfs, managed DRM actions, and PRIME/TTM mmap helpers.
- Integration role: for simple framebuffer-style drivers with dedicated VRAM. It installs `dev->vram_mm`, creates GEM objects that can live in VRAM or system memory, and pins scanout buffers into VRAM during plane updates.
- Risks: vmap lifetime is decoupled from actual unmap; helper delays `ttm_bo_vunmap()` until move/evict notification, so callers must not assume `vunmap()` tears mappings down immediately. Mode validation only approximates memory feasibility by limiting a framebuffer to half of total VRAM for atomic replacement.
- Study notes: the object free path flows through TTM destruction, then calls back into GEM cleanup. `drm_gem_vram_offset()` is only valid for pinned VRAM placements, and the helper warns if asked for a system-memory placement.
