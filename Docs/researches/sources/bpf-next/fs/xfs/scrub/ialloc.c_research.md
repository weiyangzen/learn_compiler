# Research: sources/bpf-next/fs/xfs/scrub/ialloc.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/ialloc.c`
- Purpose: scrubs inode allocation btrees (`inobt` and `finobt`), validating record structure, alignment, free/hole masks, corresponding on-disk inode clusters, and cross-references against rmap and the sibling inode tree.
- Important symbols: `struct xchk_iallocbt`, xref helpers `xchk_inobt_xref_finobt` / `xchk_finobt_xref_inobt`, cluster validators `xchk_iallocbt_check_cluster*`, alignment checker `xchk_iallocbt_rec_alignment`, record walker `xchk_iallocbt_rec`, and whole-tree entry point `xchk_iallocbt`.
- Dependencies/integration: uses generic scrub btree walker, inobt lookup/rec decoders, inode cluster buffer mapping, `xchk_inode_is_allocated`, rmap cross-reference helpers, and AG cursor setup from scrub state. Setup may enable drain when intent activity must quiesce.
- Risks/study notes: large-block geometries where one cluster spans multiple inobt records are a major complexity; the `next_startino` / `next_cluster_ino` state machine enforces sequencing. The code intentionally returns `-EDEADLOCK` in some ambiguous cache-vs-disk free-mask cases unless `TRY_HARDER` is set.
