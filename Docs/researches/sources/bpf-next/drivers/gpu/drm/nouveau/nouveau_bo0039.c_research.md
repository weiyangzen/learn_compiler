# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo0039.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo0039.c`
- Purpose: NV04-class M2MF copy engine support for BO migration.
- Important symbols/config: `nv04_bo_move_m2mf()` emits `NV039` methods to copy page-sized lines between source/destination DMA contexts; `nv04_bo_move_init()` binds the object and notify DMA.
- Dependencies/integration: selected from `nouveau_bo_move_init()` for class `0x0039`; uses push macros from `nouveau_dma.h` and channel VRAM/TT context handles.
- Risks/study notes: strictly 32-bit offsets and page-looped copies; old hardware assumptions are baked in. Useful baseline for understanding how later move helpers evolve.
