# Research: sources/bpf-next/fs/freevxfs/vxfs_super.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_super.c`
- Purpose: VxFS filesystem registration and mount/superblock lifecycle implementation.
- Important symbols: `vxfs_fill_super()`, `vxfs_try_sb_magic()`, `vxfs_put_super()`, `vxfs_statfs()`, `vxfs_reconfigure()`, inode slab alloc/free hooks, `vxfs_fs_type`, `vxfs_init()/vxfs_cleanup()`.
- Dependencies/integration: uses fs_context-based mount API, block-device superblock helpers, OLT/fshead bootstrap, root inode instantiation, and a dedicated inode slab cache with restricted usercopy window.
- Risks: mount supports only read-only mode and two hard-coded superblock locations/endian conventions; partial-failure cleanup is manual; unsupported version handling returns early.
- Study notes: the mount sequence is: allocate `vxfs_sb_info` -> probe superblock/byte order -> set final block size -> read OLT -> read fileset headers -> `vxfs_iget(VXFS_ROOT_INO)` -> `d_make_root()`.
