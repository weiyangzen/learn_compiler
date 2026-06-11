# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pt_walk.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt_walk.c`
- Purpose: generic GPU page-table walker over arbitrary level counts/shifts.
- Important symbols: `xe_pt_walk_range()`, `xe_pt_walk_shared()`, internal helpers `xe_pt_addr_end()` and `xe_pt_next()`.
- Dependencies/integration: used by PT bind/unbind/zap logic through callback ops in `xe_pt.c`.
- Risks/study notes: `shared_pt_mode` changes traversal semantics significantly by skipping private entries and additionally invoking callbacks for the root. Callbacks control descent through `enum page_walk_action`.
