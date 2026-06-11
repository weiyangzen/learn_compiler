# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_boa0b5.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_boa0b5.c`
- Purpose: NVE0+ copy engine helper using `NVA0B5`.
- Important symbols/config: `nve0_bo_move_copy()` emits a single multi-line DMA launch with explicit `LAUNCH_DMA` bitfields for pitch layout, virtual addressing, flush, and non-pipelined transfer; `nve0_bo_move_init()` binds the object with raw `0x0000`.
- Dependencies/integration: preferred by `nouveau_bo_move_init()` for many newer COPY/GRCE classes (`0xa0b5` through `0xcab5` table entries).
- Risks/study notes: unlike older helpers, this does not manually page-loop; it depends on hardware multi-line support and the `PFN_UP(new_reg->size)` line count fitting device limits.
