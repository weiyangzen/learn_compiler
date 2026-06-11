# Research: sources/bpf-next/fs/btrfs/disk-io.h

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/disk-io.h`
- Purpose: declares the disk/tree I/O, root-management, superblock, and mount/unmount interfaces exposed by `disk-io.c`.
- Important symbols/configuration:
  - `BTRFS_SUPER_MIRROR_MAX`, `BTRFS_SUPER_MIRROR_SHIFT`, `BTRFS_BDEV_BLOCKSIZE`.
  - `btrfs_sb_offset()` computes mirror offsets for superblock copies.
  - `btrfs_grab_root()` provides safe refcount acquisition without guaranteeing the root is not being dropped.
- Exported APIs:
  - Mount/lifecycle: `open_ctree()`, `close_ctree()`, `btrfs_init_fs_info()`, `btrfs_free_fs_info()`, `btrfs_start_pre_rw_mount()`.
  - Validation/I/O: `btrfs_check_super_csum()`, `btrfs_validate_super()`, `btrfs_validate_extent_buffer()`, `btrfs_read_extent_buffer()`, `btree_csum_one_bio()`.
  - Root management: `btrfs_read_tree_root()`, `btrfs_get_fs_root()`, `btrfs_get_new_fs_root()`, `btrfs_get_fs_root_commit_root()`, `btrfs_put_root()`, `btrfs_drop_and_free_fs_root()`.
  - Transaction/superblock write helpers: `write_all_supers()`, `btrfs_commit_super()`, cleanup helpers.
- Dependencies:
  - Pulls in `ctree.h`, `bio.h`, `ordered-data.h`; the interface surface is tightly coupled to core Btrfs types.
- Integration role:
  - Serves as the primary cross-subsystem contract for tree-root access and filesystem open/close behavior.
- Risks:
  - Many functions expose low-level invariants without documenting them in the header; callers need code knowledge from `disk-io.c`.
- Study notes:
  - The header is a good map of what `disk-io.c` owns: tree block reading, roots, superblocks, and global fs lifecycle.
