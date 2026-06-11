# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo90b5.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo90b5.c`
- Purpose: NVC0/Kepler “COPY” engine helper for BO migration.
- Important symbols/config: `nvc0_bo_move_copy()` is structurally similar to `nva3_bo_move_copy()` but uses `NV90B5` and `PUSH_NVIM` for launch, batching up to 8191 pages.
- Dependencies/integration: chosen by `nouveau_bo_move_init()` for `0x90b5/0x90b8` style engines; relies on prepared VMAs and common push infrastructure.
- Risks/study notes: comments again note class/API mismatch with NVIDIA naming; implementation is intentionally thin and hardware-specific.
