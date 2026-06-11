# Research: sources/bpf-next/fs/xfs/scrub/nlinks_repair.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/nlinks_repair.c`
- Purpose: repairs inode link counts using the live shadow counts left behind by scrub, optionally reattaching orphaned files to `/lost+found`.
- Important symbols: `xrep_setup_nlinks`, `xrep_nlinks_repair_inode`, `xrep_nlinks_is_orphaned`, `xrep_nlinks_iunlink_remove`, and top-level `xrep_nlinks`; it updates unlinked-list membership and `i_nlink`, and may invoke orphanage adoption before recalculating totals.
- Dependencies/integration: consumes `struct xchk_nlink_ctrs` from scrub, uses `xfarray_load_sparse` under `xnc->lock`, integrates with orphanage helpers (`xrep_orphanage_*`, `xrep_adoption_*`), and uses per-inode repair transactions with proper XFS IOLOCK/ILOCK ordering.
- Risks/study notes: repair is disabled for `!xfs_has_ftype` because directory child-link counts are otherwise ambiguous. There is an explicit “unfixable” path for non-directories with observed `children != 0`, and the function intentionally tolerates no-op outcomes when resource acquisition or concurrency makes a full fix unsafe.
