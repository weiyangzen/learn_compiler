# Research: sources/bpf-next/fs/btrfs/fs.h

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/fs.h`
- Purpose: central Btrfs filesystem definitions for this subset: feature flags, mount options, core runtime state, `btrfs_fs_info`, cluster/discard structures, checksum context, and many inline helpers.
- Important symbols/config: block-size limits (`BTRFS_MIN_BLOCKSIZE`, `BTRFS_MAX_BLOCKSIZE`), trim limits, feature masks, mount-option bits including `SPACE_CACHE`, `FREE_SPACE_TREE`, `DISCARD_SYNC`, `DISCARD_ASYNC`; structs `btrfs_free_cluster`, `btrfs_discard_ctl`, `btrfs_fs_info`, `btrfs_csum_ctx`; helpers like `btrfs_is_zoned`, `btrfs_test_opt`, `btrfs_fs_compat_ro`, `btrfs_set_fs_compat_ro`, `inode_to_fs_info`, `btrfs_alloc_write_mask`.
- Dependencies/integration: this header is the shared substrate for every file in the subset. `free-space-cache.c` uses block-group/cluster/discard/zoned fields extensively; `free-space-tree.c` uses feature flags, block-group cache tree, and root selection; `inode-item.c` uses transaction/root/inode definitions.
- Risks/study notes: `btrfs_fs_info` is large and highly concurrent; for this subset the relevant fields are block-group cache trees, discard control, feature flags, roots, sizes, and exclusive-op state. Many helpers encode locking/visibility assumptions via `READ_ONCE`/`WRITE_ONCE`, so treat them as part of the ABI between subsystems.
