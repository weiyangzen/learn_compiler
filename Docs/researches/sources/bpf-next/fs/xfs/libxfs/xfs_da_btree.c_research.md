# Research: sources/bpf-next/fs/xfs/libxfs/xfs_da_btree.c

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_da_btree.c`
- Purpose: core implementation of XFS directory/attribute DA Btree operations: state allocation, node header translation, buffer verification, lookup descent, split/join/rebalance, sibling link maintenance, and inode block grow/shrink helpers.
- Important symbols: `xfs_da_state_{alloc,free,reset}`, `xfs_da3_node_hdr_{from,to}_disk`, `xfs_da3_node_{read,create,split,rebalance,add,remove,unbalance}`, `xfs_da3_{split,join,root_split,root_join}`, `xfs_da3_node_lookup_int`, `xfs_da3_fixhashpath`, `xfs_da_{grow,shrink}_inode`, `xfs_da_hashname`.
- Dependencies: tightly coupled to `xfs_da_format.h` on-disk layouts, `xfs_da_btree.h` state/geometry, dir leaf helpers (`xfs_dir2_leaf*`), attr leaf helpers (`xfs_attr3_leaf*`), transaction/buffer APIs, and mount geometry (`m_dir_geo`, `m_attr_geo`). Verifier logic switches between v2/v3 node/leaf formats by magic number and `xfs_has_crc`.
- Integration role: this is the shared “middle layer” between generic directory/attr callers and format-specific leaf code. Directory code uses it for hash-tree navigation and structural updates; attr code reuses the same node machinery and mapping/buffer helpers.
- Risks: correctness depends on exact hash ordering, sibling pointer maintenance, and `state->path` / `altpath` bookkeeping across splits and joins; error handling often escalates to sick-metadata marking and corruption returns. `__xfs_da3_node_remove` propagates `btree[index - 1]` as the new hash, so callers must avoid invalid “remove only/first entry” contexts unless higher-level logic guarantees safety.
- Study notes: read in this order: verifiers/buf ops, `xfs_da3_node_lookup_int`, split path (`xfs_da3_split` through `xfs_da3_root_split`), join path (`xfs_da3_join` through `xfs_da3_root_join`), then inode mapping helpers. The v2/v3 header abstraction is central to understanding the whole file.
