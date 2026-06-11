# Research: sources/bpf-next/fs/hfs/btree.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/btree.c`
- Purpose: opens/closes HFS B-trees, persists header metadata, and manages the node-allocation bitmap stored inside B-tree header/map nodes.
- Important symbols: `hfs_btree_open()` loads the B-tree inode/fork, reads the header node into page cache, validates `node_size`, `node_count`, and `max_key_len`; `hfs_btree_write()` writes back mutable header fields; `hfs_bmap_reserve()/alloc()/free()` extend the backing file and manipulate allocation bits.
- Dependencies/integration: uses HFS fork metadata from MDB fields, inode mapping ops `hfs_btree_aops`, extent lookup via `hfs_ext_find_block()`, and node cache helpers like `hfs_bnode_find()`/`hfs_bnode_create()`. It underpins all higher-level catalog/extent tree operations.
- Risks/study notes: bitmap walking is byte/bit-order sensitive and assumes specific map-record indices (`record 2` in header, `record 0` in map nodes). Header loading copies raw blocks into a folio before parsing on-disk big-endian fields; mismatched sizes or corrupt extent records abort mount-time tree open.
