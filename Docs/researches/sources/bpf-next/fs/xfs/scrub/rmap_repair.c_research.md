# Research: sources/bpf-next/fs/xfs/scrub/rmap_repair.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rmap_repair.c`
Purpose: rebuild the AG rmapbt by scanning AG metadata and every inode, maintaining a live-updated in-memory rmap shadow tree while AG locks are dropped, then bulk-loading a new on-disk tree and reaping the old one. Key pieces are `struct xrep_rmap`, shadow-tree insertion via `xrep_rmap_stash`, inode/fork scanners, live update hook `xrep_rmapbt_live_update`, iterative space reservation in `xrep_rmap_reserve_space`, and old-tree discovery via gap-minus-bnobt logic in `xrep_rmap_remove_old_tree`; risks/study notes: this is the most concurrency-sensitive code in the set, depends on `XCHK_FSGATES_RMAP`, empty transactions during iscan, and precise accounting of OWN_AG records so the rebuilt tree does not miss self-describing metadata.
