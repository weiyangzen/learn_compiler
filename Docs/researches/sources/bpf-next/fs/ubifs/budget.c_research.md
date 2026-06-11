# Research: sources/bpf-next/fs/ubifs/budget.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/ubifs/budget.c`
- Purpose: UBIFS budgeting subsystem that pessimistically reserves flash space for data/index growth and triggers reclaim when space appears exhausted.
- Important symbols: `make_free_space()` retries writeback, GC, and commit; `ubifs_calc_min_idx_lebs()` and `ubifs_calc_available()` estimate reserved index space vs usable space; `ubifs_budget_space()` accounts `idx_growth`, `data_growth`, `dd_growth` and may set `nospace` flags; `ubifs_release_budget()` moves reserved index growth into `uncommitted_idx`; `ubifs_get_free_space_nolock()` converts internal availability into user-visible free space.
- Dependencies: VFS writeback (`writeback_inodes_sb_nr`), UBIFS GC/commit/lprops internals, `space_lock`, reserved-pool UID/GID policy.
- Integration role: central admission-control path for writes and metadata changes; ensures there is always enough headroom to flush liabilities and commit safely.
- Risks: calculations are deliberately approximate; correctness relies on pessimism, alignment assumptions, and synchronized counters. Fast-path budget requests can fail without reclaim attempts.
- Study notes: understand the three growth buckets and why reported free space is smaller than raw flash free space. This file is key to UBIFS “never overcommit the journal/index” design.
