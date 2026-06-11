# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2_leaf.c

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_leaf.c`
- Purpose: manages single-leaf directory format (`leaf1`) and leaf blocks used by node format (`leafn`), including header translation, verification, insertion/removal, stale-entry compaction, and conversions between block, leaf, and node forms.
- Important symbols/configuration: `xfs_dir2_leaf_hdr_from_disk` / `_to_disk` normalize v2/v3 headers into `xfs_dir3_icleaf_hdr`; `xfs_dir3_leaf_verify` and buf ops enforce structure and CRC checks; `xfs_dir2_leaf_addname`, `xfs_dir2_leaf_lookup`, `xfs_dir2_leaf_removename`, `xfs_dir2_leaf_replace` implement leaf-format operations; `xfs_dir3_leaf_find_entry`, `xfs_dir3_leaf_compact`, `xfs_dir3_leaf_compact_x1` manage stale slots; `xfs_dir2_block_to_leaf` and `xfs_dir2_node_to_leaf` handle format transitions.
- Dependencies: uses data-block routines from `xfs_dir2_data.c`, free/bmap routines from node code, DA geometry, and transaction buffer logging. CRC-aware behavior depends on `xfs_has_crc`.
- Integration role: sits between pure block directories and multi-block node directories; leaf1 carries the bests table inline, while leafn is the searchable leaf level of the dir/attr btree.
- Risks: stale-count bookkeeping must match actual `NULL_DATAPTR` entries; bests-table space calculations are tight; conversion paths assume earlier compaction or stale cleanup and can corrupt layout if count/tail math drifts.
- Study notes: follow `xfs_dir2_leaf_addname` for the whole policy stack: hash search, bests selection, optional compact, data-block allocation/update, then leaf-entry insertion.
