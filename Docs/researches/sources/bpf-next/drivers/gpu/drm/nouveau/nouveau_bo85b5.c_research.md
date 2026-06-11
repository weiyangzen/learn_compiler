# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo85b5.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo85b5.c`
- Purpose: NVA3-era page-loop copy helper.
- Important symbols/config: `nva3_bo_move_copy()` emits `NV85B5` commands in batches of up to 8191 pages, setting 64-bit src/dst addresses and page-sized line geometry, then triggers with raw method `0x0300 = 0x00000110`.
- Dependencies/integration: selected from `nouveau_bo_move_init()` for class `0x85b5`; consumes temporary VMA addresses from move prep.
- Risks/study notes: comment explicitly says class compatibility with NVIDIA’s naming is still not cleaned up; method values are hard-coded and should be treated as HW ABI.
