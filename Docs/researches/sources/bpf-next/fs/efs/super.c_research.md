# Research: sources/bpf-next/fs/efs/super.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/super.c`
- Purpose: filesystem registration, superblock validation, inode cache management, SGI volume-header parsing, and statfs.
- Important symbols: `efs_fs_type`, `efs_validate_vh()`, `efs_validate_super()`, `efs_fill_super()`, `efs_statfs()`, inode cache init/destroy helpers, and `efs_export_ops`.
- Dependencies/integration: mount path reads SGI volume header block 0, optionally finds an EFS slice, then reads the EFS superblock and root inode. Uses block-device mounts only.
- Risks: many early returns after allocating `s_fs_info`; ownership depends on `kill_sb()`. Filesystem is forcibly read-only on mount. Volume-header checksum and partition parsing are strict.
- Study notes: this file explains disk discovery: SGI label first, then EFS superblock at `fs_start + EFS_SUPER`. `statfs()` derives counts from superblock geometry, not from live scans.
