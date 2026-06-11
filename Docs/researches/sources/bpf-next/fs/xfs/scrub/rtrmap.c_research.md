# Research: sources/bpf-next/fs/xfs/scrub/rtrmap.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtrmap.c`
Purpose: scrub the realtime rmap btree for record validity, mergeability, illegal overlap, and consistency with rtbitmap and rtrefcount state. Core logic is `xchk_setup_rtrmapbt` -> `xchk_rtrmapbt` -> `xchk_rtrmapbt_rec`, backed by `xchk_rtrmapbt_check_mergeable`, `xchk_rtrmapbt_check_overlapping`, and rt xref helpers like `xchk_xref_has_rt_owner`; risks/study notes: overlap is only legal for realtime reflink shareable data extents, the scrubber first validates the metadata inode forks, and the exported helpers are reused by rtbitmap/rgsuper/refcount scrub to reason about realtime ownership.
