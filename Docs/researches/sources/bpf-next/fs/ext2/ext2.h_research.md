# Research: sources/bpf-next/fs/ext2/ext2.h

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/ext2.h`
- Central internal header: ext2 in-memory structs, on-disk structs, mount/feature flags, macros, helper prototypes, and block/inode layout constants.
- Important symbols: `struct ext2_sb_info`, `struct ext2_inode_info`, `struct ext2_super_block`, `struct ext2_group_desc`, `struct ext2_inode`, allocation/reservation structs, feature-test macros, and exported helpers like `EXT2_SB()`, `EXT2_I()`, `ext2_group_first_block_no()`.
- Dependencies/integration: all ext2 C files depend on this header; it bridges VFS objects with ext2-private state and preserves on-disk ABI definitions.
- Risks/study notes: this file is the best map of ext2’s architecture; pay attention to lock commentary (`s_lock`, `i_meta_lock`, `truncate_mutex`) and to feature bits because several runtime behaviors depend directly on them.
