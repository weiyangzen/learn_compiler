# Research: sources/bpf-next/fs/hfs/inode.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/inode.c`
- Purpose: inode allocation, iget/read/writeback, address-space ops, resource-fork pseudo-entries, and file open/release/fsync/setattr behavior for HFS.
- Important symbols: `hfs_aops`/`hfs_btree_aops` wire `hfs_get_block()` into buffered I/O; `hfs_new_inode()` allocates new CNIDs and initializes file/dir defaults; `hfs_read_inode()` populates VFS inode state from catalog records; `hfs_write_inode()` writes catalog and B-tree metadata back; `hfs_file_lookup()` exposes `"rsrc"` as a synthetic resource-fork inode.
- Dependencies/integration: depends on catalog keys/records, extent writeback, `hfs_btree_write()` for special tree inodes, and superblock dirtying through `hfs_mark_mdb_dirty()`. `hfs_release_folio()` ties page eviction to B-tree node-cache lifetime.
- Risks/study notes: inode writeback has special cases for root/ext/catalog CNIDs and separate handling for resource forks vs main forks. Resource-fork linkage (`rsrc_inode`) and HFS permission emulation are both nonstandard VFS behaviors worth tracing carefully.
