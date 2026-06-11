# Research: sources/bpf-next/fs/btrfs/super.h

Source group: `group-003544-3d0d1f0c2ced`
Grouped report: `Docs/researches/groups/group-003544-3d0d1f0c2ced_research.md`

## `sources/bpf-next/fs/btrfs/super.h`
Purpose: small public header for superblock-related helpers and exported functions.

- Important symbols:
  declarations for `btrfs_check_options()`, `btrfs_sync_fs()`, `btrfs_get_subvol_name_from_objectid()`, `btrfs_set_free_space_cache_settings()`.
  `btrfs_sb()` is the standard typed accessor from `struct super_block` to `struct btrfs_fs_info`.
  `btrfs_set_sb_rdonly()` / `btrfs_clear_sb_rdonly()` update both VFS `SB_RDONLY` and Btrfs internal `BTRFS_FS_STATE_RO`.
- Dependencies visible here:
  VFS `super_block` and Btrfs filesystem-state bits from `fs.h`.
- Integration role:
  provides the tiny cross-file interface for superblock state transitions and option validation.
- Risks:
  the read-only helpers intentionally mutate both VFS and Btrfs state; callers must use them instead of flipping only `sb->s_flags`.
- Study notes:
  despite its size, this header encodes an important invariant: VFS RO state and Btrfs internal RO bit must move together.
