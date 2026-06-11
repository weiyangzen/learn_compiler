# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pt_walk.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt_walk.h`
- Purpose: generic walker types, callbacks, and address/offset helpers.
- Important symbols: `struct xe_ptw`, `struct xe_pt_walk`, `struct xe_pt_walk_ops`, `xe_pt_covers()`, `xe_pt_num_entries()`, `xe_pt_offset()`.
- Dependencies/integration: foundational header for `xe_pt.c` and any other GPU PT walker consumers.
- Risks/study notes: `walk->shifts` may change during traversal, which `xe_pt.c` uses for compact-vs-normal L0 tables; helpers therefore must always be interpreted relative to the current walk state.
