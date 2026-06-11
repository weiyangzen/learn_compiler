# Research: sources/bpf-next/fs/hfs/btree.h

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/btree.h`
- Purpose: shared HFS B-tree interface and in-memory type definitions.
- Important symbols: `struct hfs_btree` tracks root/leaf counts, node geometry, hash cache, and `tree_lock`; `struct hfs_bnode` represents a page-backed node with sibling/parent ids and refcounting; `struct hfs_find_data` carries active search cursor state including offsets/lengths.
- Dependencies/integration: includes `hfs_fs.h` for superblock/inode types and exports APIs from `btree.c`, `bnode.c`, `brec.c`, and `bfind.c`. The function-pointer typedef `btree_keycmp` is the pluggable comparator for catalog vs extent trees.
- Risks/study notes: the API exposes raw offset arithmetic and mutable `hfs_find_data`, so callers must respect locking and lifetime rules. `NODE_HASH_SIZE` and bnode hash/refcount behavior are central to cache correctness.
