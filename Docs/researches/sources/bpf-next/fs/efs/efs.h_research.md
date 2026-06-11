# Research: sources/bpf-next/fs/efs/efs.h

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/efs.h`
- Purpose: shared on-disk/in-memory EFS format definitions and public prototypes.
- Important symbols: `efs_extent`, `efs_dinode`, `efs_inode_info`, directory structures (`efs_dir`, `efs_dentry`), geometry constants (`EFS_BLOCKSIZE`, `EFS_DIRBSIZE`), and helpers/macros like `INODE_INFO()`, `SUPER_INFO()`, `EFS_SLOTAT()`.
- Dependencies/integration: all EFS source files consume these layout definitions; extent decoding logic in `inode.c` depends on the exact packed 8-byte extent layout.
- Risks: bitfield-based `efs_extent.cooked` representation is endian-sensitive, so code uses `extent_copy()` rather than direct access from disk.
- Study notes: this header is the best compact description of EFS: 512-byte blocks, extent-based files, fixed-size 128-byte inodes, and slot-compressed directories.
