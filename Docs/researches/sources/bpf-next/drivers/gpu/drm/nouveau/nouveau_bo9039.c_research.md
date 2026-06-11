# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo9039.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo9039.c`
- Purpose: NVC0/Fermi M2MF move helper using class `NV9039`.
- Important symbols/config: `nvc0_bo_move_m2mf()` emits 64-bit src/dst offsets, pitch geometry, and `LAUNCH_DMA` flags for pitch-to-pitch copies; `nvc0_bo_move_init()` only sets the object.
- Dependencies/integration: selected for class `0x9039`; depends on the generic move path to create source/destination VMA mappings.
- Risks/study notes: still page-loop-based and pitch-only; no tiled handling here, unlike `NV5039`. Watch the fixed `COMPLETION_TYPE`/`INTERRUPT_TYPE` settings if debugging hangs.
