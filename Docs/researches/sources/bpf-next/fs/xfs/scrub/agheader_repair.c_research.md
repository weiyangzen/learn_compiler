# Research: sources/bpf-next/fs/xfs/scrub/agheader_repair.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/agheader_repair.c`

Purpose: Repairs damaged AG headers and secondary superblocks by reconstructing header state from surviving btrees, rmap data, AGFL contents, and in-core unlinked inode state.

Important symbols/configuration:
- `xrep_superblock` rewrites secondary supers from primary `mp->m_sb`, clearing `NEEDSREPAIR` and log incompat flags on CRC filesystems.
- `xrep_agf` rebuilds AGF roots/counters; it requires `rmapbt` and uses `xrep_find_ag_btree_roots`.
- `xrep_agfl` reconstructs AGFL membership from `OWN_AG` rmap records minus active metadata blocks and minus crosslinked extents.
- `xrep_agi` rebuilds AGI roots/counters and reconstructs unlinked inode buckets.
- Helper structs: `xrep_agf_allocbt`, `xrep_agfl`, `xrep_agfl_fill`, `xrep_agi` carry staged reconstruction state.

Dependencies/integration:
- Depends on repair infrastructure: `xrep_roll_ag_trans`, `xrep_reap_agblocks`, `xfarray`, `xagb_bitmap`, `xagino_bitmap`, `xrep_find_ag_btree`.
- Uses transactional logging (`xfs_trans_buf_set_type`, `xfs_trans_log_buf`, `xfs_alloc_log_agf`) and explicitly reinitializes `perag` flags/counters after commit.
- AGI repair integrates with live inode cache via `xfs_iunlink_lookup`, `xchk_iget`, `xfs_iunlink_log_inode`, radix tree scans of `pag_ici_root`.

Risks:
- Several “chicken and egg” paths rely on partially trusted AGF/AGFL/rmap state just long enough to recover roots; failures return `-EFSCORRUPTED`.
- AGI unlinked-list repair is concurrency-sensitive and intricate: it stages forward/back links separately and may reload on-disk unlinked inodes into cache.
- Error recovery reverts in-memory buffers and clears `XFS_AGSTATE_*_INIT`, so partial failure must leave per-AG state stale rather than trusted.

Study notes:
- `xrep_agf_find_btrees` and `xrep_agfl_collect_blocks` are the core reconstruction algorithms for freespace metadata.
- `xrep_iunlink_rebuild_buckets` is the core AGI repair flow; read it alongside `xrep_iunlink_commit`.
- This file shows the standard repair pattern: find surviving indexes, rewrite header, recompute counters from btrees, log buffer, refresh in-core state, roll transaction.
