# Research: sources/bpf-next/fs/xfs/scrub/refcount_repair.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/refcount_repair.c`
Purpose: rebuild an AG refcountbt from rmap data by deriving shared-overlap levels plus CoW staging extents, then bulk-loading a staged tree and reaping old blocks. Important symbols are `struct xrep_refc`, `xrep_refc_find_refcounts`, `xrep_refc_walk_rmaps`, `xrep_refc_stash`, `xrep_refc_sort_records`, and `xrep_refc_build_new_tree`; dependencies include `rcbag`, `xfarray`, `xrep_newbt`, AG cursors from `repair.c`, and rmap ownership filters in `xrep_refc_rmap_shareable`; risks/study notes: correctness depends on rmap ordering and shareability filters, records are clamped to `XFS_REFC_REFCOUNT_MAX`, and old refcountbt blocks are discovered via `XFS_RMAP_OWN_REFC` and freed only after the new root is committed.
