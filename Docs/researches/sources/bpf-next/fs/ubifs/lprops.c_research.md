# Research: sources/bpf-next/fs/ubifs/lprops.c

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/lprops.c`
- Purpose: implements logical eraseblock property management and categorization, including heaps/lists used for fast free-space, dirty-space, freeable, and index-GC candidate selection.
- Important symbols/config: categories include `LPROPS_EMPTY`, `LPROPS_FREEABLE`, `LPROPS_FRDI_IDX`, `LPROPS_DIRTY`, `LPROPS_DIRTY_IDX`, `LPROPS_FREE`, and `LPROPS_UNCAT`. Heap ordering is driven by `get_heap_comp_val()` and bounded by `LPT_HEAP_SZ`.
- Core flow: `ubifs_categorize_lprops()` decides category from `free`, `dirty`, `flags`, `dead_wm`, and `min_idx_node_sz`; `ubifs_add_to_cat()`, `ubifs_remove_from_cat()`, and `change_category()` maintain heaps/lists; `ubifs_change_lp()` is the central mutator that updates per-LEB state and global space statistics (`total_free`, `total_dirty`, `total_used`, `total_dead`, `total_dark`, `empty_lebs`, `idx_lebs`).
- Dependencies: LPT lookup/COW machinery (`ubifs_lpt_lookup[_dirty]`), space locks and lp mutex, GC/index-GC lists, and dark-space computation via `ubifs_calc_dark()`.
- Integration role: this is the allocator/accounting backbone feeding journal space reservation, GC candidate selection, commit-time freeable/index-freeable discovery, and global budgeting decisions.
- Risks/study notes: category membership and aggregate counters must stay exactly synchronized; the file contains extensive debug validators because a small accounting drift can cascade into false `ENOSPC`, bad GC choices, or corruption recovery confusion. `ubifs_change_lp()` is the mutation choke point and the safest place to study system-wide space invariants.
