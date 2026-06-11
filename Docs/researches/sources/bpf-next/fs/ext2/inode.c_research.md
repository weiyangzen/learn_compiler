# Research: sources/bpf-next/fs/ext2/inode.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/inode.c`
- Core inode/block-mapping engine: inode read/write, indirect-tree block mapping/allocation, truncate, fiemap/iomap support, eviction, and attribute changes.
- Important symbols: `ext2_iget()`, `ext2_write_inode()`, `ext2_get_block()`, `ext2_get_blocks()`, `ext2_iomap_ops`, `ext2_truncate_blocks()`, `ext2_setsize()`, `ext2_set_inode_flags()`, `ext2_set_file_ops()`.
- Dependencies/integration: ties together `balloc.c`, `ialloc.c`, DAX/iomap, pagecache, xattrs/ACLs, and device encoding for special files; almost every file/data path in ext2 flows through this file.
- Risks/study notes: indirect-chain handling (`Indirect`, `ext2_get_branch()`, `verify_chain()`) is the main concurrency/corruption-sensitive logic; truncate and allocation synchronize via `truncate_mutex` and `i_meta_lock`; large-file feature promotion is triggered during inode writeback.
