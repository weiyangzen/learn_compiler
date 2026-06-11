# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ag.c

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ag.c`
- Purpose: allocation-group lifecycle and geometry management. It initializes per-AG structures, computes AG/inode ranges, prepares on-disk headers for growfs, updates tail AG geometry after grow/shrink, and reports AG geometry.
- Important symbols: `xfs_initialize_perag_data` rebuilds incore superblock counters from AGF/AGI; `xfs_initialize_perag` / `xfs_perag_alloc` create per-AG state; `xfs_ag_init_headers` and helpers (`xfs_agfblock_init`, `xfs_agiblock_init`, `xfs_rmaproot_init`, etc.) format new AG metadata; `xfs_ag_shrink_space` and `xfs_ag_extend_space` mutate the last AG’s size; `xfs_ag_get_geometry` exports AG stats.
- Dependencies: tightly coupled to AGF/AGI readers, free-space/inode/rmap/refcount btree layout helpers, transaction code, per-AG reservation code, group abstraction (`xfs_group_*`), and mount feature predicates such as `xfs_has_rmapbt`, `xfs_has_finobt`, `xfs_has_reflink`.
- Integration role: this is the bridge between XFS geometry policy and concrete AG metadata layout. Growfs/shrinkfs paths, mount-time counter reconstruction, and per-AG object lifecycle all run through here.
- Risks: header initialization is feature-sensitive and must exactly match on-disk format; shrink/extend manipulate last-AG geometry under transaction and reservation constraints; counter reconstruction treats mismatches as corruption and marks filesystem health state.
- Study notes: `struct aghdr_init_data` plus the `xfs_aghdr_grow_data` table are the best entry point for understanding how XFS lays out a fresh AG.
