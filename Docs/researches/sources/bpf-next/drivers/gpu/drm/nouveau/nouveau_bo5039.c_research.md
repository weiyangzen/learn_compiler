# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo5039.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo5039.c`
- Purpose: NV50-class M2MF move helper with support for tiled/blocklinear memory.
- Important symbols/config: `nv50_bo_move_m2mf()` programs `NV5039` source/destination layouts, block size/origin, 64-bit offsets, and chunked copies up to 4 MiB; `nv50_bo_move_init()` binds notify and VRAM DMA contexts.
- Dependencies/integration: relies on `nouveau_mem(old_reg)->vma[]` temporary mappings prepared by higher-level move code and on `mem->kind` to decide tiled vs pitch layout.
- Risks/study notes: assumes temporary VMM mappings already exist and uses old resource’s `vma[0]/vma[1]` for both sides; failures in prep/cleanup can strand mapping state.
