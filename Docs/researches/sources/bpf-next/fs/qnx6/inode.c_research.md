# Research: sources/bpf-next/fs/qnx6/inode.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx6/inode.c`
- Purpose: core QNX6 mount, superblock validation/selection, inode loading, block mapping through multi-level pointer trees, and statfs support.
- Important symbols: mount pipeline `qnx6_fill_super()` with dual-superblock CRC/serial selection; endian-aware block resolver `qnx6_get_devblock()` / `qnx6_block_map()`; inode loader `qnx6_iget()`; mount option parser for `mmi_fs`; private inode helpers for `Inode` and `Longfile` root nodes.
- Dependencies/config: depends on CRC32, buffer-head and folio pagecache APIs, fs_context mount API, and optional `qnx6_mmi_fill_super()`.
- Integration role: main bridge from raw QNX6 disk layout to VFS, including filesystem-wide endianness handling and alternate MMI superblock handling.
- Risks: pointer-tree walking trusts `di_filelevels` within a configured maximum; missing `brelse()` on some error returns in `qnx6_block_map()` would be worth checking closely; mount is hard read-only.
- Study notes: the driver chooses the active superblock by comparing `sb_serial`; understanding `s_blks_off`, `s_ptrbits`, and the private `inodes`/`longfile` pseudo-inodes is key to the rest of the implementation.
