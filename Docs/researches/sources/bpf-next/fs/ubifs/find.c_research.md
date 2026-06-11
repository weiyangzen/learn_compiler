# Research: sources/bpf-next/fs/ubifs/find.c

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/find.c`
Purpose: LEB selection logic for GC, free-space allocation, and index allocation/consolidation. It searches lprops heaps/lists first, then scans the LPT as fallback.

Important symbols/configuration:
- `struct scan_data`: scan callback input/output for minimum space, empty-LEB allowance, selected `lnum`, and index exclusion.
- `valuable()`: heuristic deciding whether scanned lprops should be cached in memory.
- Dirty-space selection: `scan_for_dirty_cb()`, `scan_for_dirty()`, `ubifs_find_dirty_leb()`.
- Free-space selection: `scan_for_free_cb()`, `do_find_free_space()`, `ubifs_find_free_space()`.
- Index-specific allocation: `scan_for_idx_cb()`, `scan_for_leb_for_idx()`, `ubifs_find_free_leb_for_idx()`.
- Dirty-index reuse/consolidation: `ubifs_save_dirty_idx_lnums()`, `find_dirty_idx_leb()`, `get_idx_gc_leb()`, `find_dirtiest_idx_leb()`, `ubifs_find_dirty_idx_leb()`.

Dependencies/integration:
- Depends on lprops/LPT APIs (`ubifs_get_lprops()`, `ubifs_change_lp()`, `ubifs_lpt_scan_nolock()`, lookup helpers, fast-find helpers) and budgeting state like `c->bi.min_idx_lebs`, `c->lst.*`, `c->freeable_cnt`.
- Integrates directly with GC, budgeting, commit, trivial index GC, and eraseblock unmap flows.

Risks:
- Correctness depends on careful reservation of empty LEBs for index growth; many paths explicitly exclude index LEBs or free LEBs depending on caller intent.
- `taken_empty_lebs` is temporarily adjusted before `ubifs_change_lp()` to close a race with dropped `space_lock`; comments note transient accounting skew.
- Free+dirty equal to full LEB is treated specially because such LEBs may already be unmapped or still have obsolete-on-paper data due to write buffers.
- Heuristic choices like `half_leb_size` preference for dirty index LEBs affect wear/performance tradeoffs.

Study notes:
- “Taken” is the central reservation flag; most selectors return an lprops then immediately mark it `LPROPS_TAKEN`.
- There are separate policies for “need dirty space for GC” vs “need truly free space for writing” vs “need empty/freeable space for index”.
- `ubifs_save_dirty_idx_lnums()` snapshots dirty index LEB ordering at commit start by converting cached lprops pointers into LEB numbers after sorting.
