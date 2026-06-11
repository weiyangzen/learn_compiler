# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2_node.c

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_node.c`
- Purpose: implements multi-block node-format directory operations, especially freespace blocks, leafn split/join/rebalance, node-format add/lookup/remove/replace, and conversions between leaf and node.
- Important symbols/configuration: `xfs_dir2_db_to_fdb` / `_fdindex` map data blocks to freespace blocks; `xfs_dir3_free_buf_ops` and `xfs_dir3_free_header_check` verify free blocks; `xfs_dir2_leaf_to_node` externalizes leaf1 bests into a free block; `xfs_dir2_leafn_lookup_int`, `_add`, `_remove`, `_split`, `_toosmall`, `_unbalance` manipulate leafn state; `xfs_dir2_node_addname`, `_lookup`, `_removename`, `_replace` are the public node-format entry points.
- Dependencies: relies on DA btree navigation (`xfs_da3_*`), data-block free-space mutation from `xfs_dir2_data.c`, leaf helper routines from `xfs_dir2_leaf.c`, and inode extent growth/shrink helpers.
- Integration role: this is the scalable directory format once single-block layouts overflow; free blocks track per-data-block largest freespace, leafn blocks index names by hash, and DA code handles upper tree levels.
- Risks: `state->extrablk` ownership is subtle because it sometimes carries a free block and sometimes a data block; free-table `nvalid`/`nused` and `NULLDATAOFF` semantics must stay aligned with data-block reality; split/rebalance code assumes sorted hashes and valid sibling ordering.
- Study notes: inspect `xfs_dir2_node_addname_int` together with `xfs_dir2_node_find_freeblk` to understand how node directories choose space, and compare `xfs_dir2_leafn_remove` with leaf-format removal to see where free-block maintenance diverges.
