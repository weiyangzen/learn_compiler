# Research: sources/bpf-next/fs/xfs/scrub/rmap.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rmap.c`
Purpose: scrub the AG rmapbt for record validity, mergeability, illegal overlap, stale node-key unwritten flags, and consistency with primary metadata bitmaps and refcount state. Important symbols are `struct xchk_rmap`, `xchk_rmapbt_walk_ag_metadata`, `xchk_rmapbt_check_overlapping`, `xchk_rmapbt_check_mergeable`, `xchk_rmapbt_mark_bitmap`, and exported xref helpers like `xchk_xref_is_only_owned_by`; risks/study notes: bitmap cross-referencing is intentionally disabled on partial walk failures, overlap is only allowed for reflink shareable data-fork extents, and the `OFLAG_PREEN` path explicitly detects legacy key encoding bugs rather than corruption.
