# Research: sources/bpf-next/fs/ocfs2/localalloc.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/localalloc.c`
- Purpose: implements OCFS2’s node-local allocation window, including sizing heuristics, load/shutdown/recovery, bit reservation/claim/free, and window sliding back to the global bitmap.
- Important symbols/config: `ocfs2_la_default_mb()` and `ocfs2_la_set_sizes()` compute default/max window sizes from block/cluster geometry; `ocfs2_load_local_alloc()`, `ocfs2_shutdown_local_alloc()`, `ocfs2_begin_local_alloc_recovery()`, and `ocfs2_complete_local_alloc_recovery()` manage lifecycle and crash recovery; allocation fast path is `ocfs2_reserve_local_alloc_bits()` + `ocfs2_claim_local_alloc_bits()` / `ocfs2_free_local_alloc_bits()`.
- Dependencies/integration: relies on local-alloc and global-bitmap system inodes, reservation-map helpers, journal transactions, global bitmap cluster alloc/free, and background throttling via delayed work.
- Risks/study notes: window size/state are intentionally read semi-optimistically and rechecked under stronger locking later; fragmentation or ENOSPC causes adaptive throttling/disable via `ocfs2_recalc_la_window()`; correctness hinges on clearing local state before syncing free bits back to the main bitmap to avoid double-free after errors.
