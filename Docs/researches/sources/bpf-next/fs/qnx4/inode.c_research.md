# Research: sources/bpf-next/fs/qnx4/inode.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/inode.c`
- Purpose: owns mount/superblock setup, inode instantiation, block mapping through extents/xblk chains, and statfs for QNX4.
- Important symbols: mount pipeline `qnx4_fill_super()` / `qnx4_checkroot()` / `qnx4_get_tree()`; block lookup `qnx4_block_map()` and `try_extent()`; inode reader `qnx4_iget()`; aops `qnx4_aops`; inode cache lifecycle.
- Dependencies/config: buffer-head I/O, fs_context mount API, qnx4 on-disk structs, and the bitmap helper from `bitmap.c`.
- Integration role: core filesystem implementation tying the raw on-disk inode/extents format to VFS objects.
- Risks: extent-chain traversal has early returns on I/O/signature errors and can leak semantics if corrupted metadata is trusted; filesystem is forcibly reconfigured read-only.
- Study notes: the bitmap inode is discovered by scanning the root directory for `.bitmap`, then copied into `qnx4_sb_info`; that inode powers free-space accounting later.
