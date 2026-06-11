# Research: sources/bpf-next/fs/xfs/xfs_icache.c

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_icache.c`
- Purpose: main in-core inode cache implementation: allocation/free, `xfs_iget` lookup/recycle, reclaim, speculative-preallocation/COW garbage collection, deferred inode inactivation (`inodegc`), and shrinker support.
- Important symbols/config: radix-tree tags `XFS_ICI_RECLAIM_TAG`/`XFS_ICI_BLOCKGC_TAG`; walk goals `XFS_ICWALK_RECLAIM`/`XFS_ICWALK_BLOCKGC`; `xfs_iget`, `xfs_iget_cache_hit`, `xfs_iget_cache_miss`, `xfs_reclaim_inode`, `xfs_blockgc_*`, `xfs_inodegc_*`, `xfs_icwalk*`; scan controls include `XFS_LOOKUP_BATCH`, `XFS_ICWALK_FLAG_SCAN_LIMIT`, `XFS_ICWALK_FLAG_RECLAIM_SICK`, `XFS_ICWALK_FLAG_UNION`, and `XFS_INODEGC_MAX_BACKLOG`.
- Dependencies/integration/risks: heavily tied to per-AG state (`xfs_perag`, radix tree marks, group xarray marks), workqueues, AIL pushing, reflink/quota logic, and VFS inode lifecycle. This file is central to memory-pressure behavior and reclaim correctness; study the lock/RCU choreography (`rcu_read_lock`, `pag_ici_lock`, `i_flags_lock`, inode locks) and the many `-EAGAIN` retry paths, because correctness relies on eventually re-driving races rather than blocking in hot paths.
