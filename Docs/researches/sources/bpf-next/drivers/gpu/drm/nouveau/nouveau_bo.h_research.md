# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo.h

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo.h`
- Purpose: BO type definition and exported BO/move API.
- Important symbols/config: `struct nouveau_bo` embeds `ttm_buffer_object`, placement arrays, kmap state, GPU offset, VMA list, tiling/compression fields (`page`, `kind`, `comp`, `zeta`, `mode`), and tile-region tracking. Also exports move-engine init/exec prototypes for multiple hardware classes.
- Dependencies/integration: consumed by GEM, TTM, DMA, framebuffer, channel, and move-engine code. Inline helpers like `nouveau_bo()`, `nouveau_bo_fini()`, and `nvbo_kmap_obj_iovirtual()` are common entry points.
- Risks/study notes: bitfields encode HW-facing memory layout state; changing these without updating move/map logic would be unsafe. The `NVBO_*` register-style macros are thin wrappers over mapped BO access.
