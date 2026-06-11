# Research: sources/bpf-next/fs/btrfs/disk-io.c

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/disk-io.c`
- Purpose: central Btrfs disk/tree I/O, mount/unmount, root loading, superblock validation/writing, worker/kthread lifecycle, and transaction cleanup.
- Major areas and symbols:
  - Tree block checksum/validation: `csum_tree_block()`, `btrfs_buffer_uptodate()`, `btrfs_read_extent_buffer()`, `btree_csum_one_bio()`, `btrfs_validate_extent_buffer()`.
  - Root management: `btrfs_alloc_root()`, `btrfs_global_root_insert()/delete()/...`, `btrfs_read_tree_root()`, `btrfs_get_fs_root()`, `btrfs_put_root()`, `btrfs_create_tree()`.
  - Mount path: `btrfs_init_fs_info()`, `init_mount_fs_info()`, `btrfs_init_workqueues()`, `load_global_roots()`, `btrfs_read_roots()`, `init_tree_roots()`, `open_ctree()`, `btrfs_start_pre_rw_mount()`, `btrfs_check_features()`.
  - Unmount/error cleanup: `close_ctree()`, `btrfs_cleanup_transaction()`, `btrfs_cleanup_one_transaction()`, `btrfs_cleanup_dirty_bgs()`.
  - Superblock I/O: `btrfs_validate_super()`, `btrfs_validate_write_super()`, `write_dev_supers()`, `wait_dev_supers()`, `write_all_supers()`, `btrfs_commit_super()`.
- Important configuration/behavior:
  - Supports up to `BTRFS_SUPER_MIRROR_MAX` superblock mirrors.
  - Validates superblock fields, feature dependencies, and runtime limitations such as remap-tree constraints and mixed-group restrictions.
  - Creates many dedicated workqueues including `discard_ctl.discard_workers`.
  - Starts two core kthreads: `cleaner_kthread` and `transaction_kthread`.
- Dependencies:
  - Broad integration with almost every Btrfs subsystem in the include list: transactions, block groups, free-space, qgroups, relocation, scrub, zoned mode, device replace, logging, extent trees, sysfs, etc.
  - Directly depends on `discard.h` and calls `btrfs_discard_init()`, `btrfs_discard_resume()`, `btrfs_discard_cleanup()`.
- Integration role:
  - This file is effectively the filesystem bootstrap and teardown coordinator.
  - It wires on-disk metadata validation to in-memory objects (`btrfs_root`, `extent_buffer`, `btrfs_fs_info`) and ensures background workers exist before subsystems start using them.
  - Error paths abort transactions, stop workers, drop roots, free block groups, and invalidate page cache state.
- Risks:
  - Extremely high concurrency complexity: many locks, workqueues, kthreads, refcounts, and staged shutdown ordering.
  - Mount/unmount error paths are intricate; missing one flush or kthread park/stop can cause UAFs or hangs. The comments in `close_ctree()` document several past race classes.
  - Superblock write path must tolerate partial device failure while preserving primary-super semantics.
  - Root caching distinguishes global roots, fs roots, commit-root-only temporary roots, and dead roots; misuse can break consistency.
- Study notes:
  - `open_ctree()` is the main control-flow spine for mount.
  - `close_ctree()` is worth studying as a shutdown-order reference; it documents subsystem dependencies better than many headers.
  - Global-root support is feature-sensitive (`EXTENT_TREE_V2`), and remap-tree support changes which roots exist and how they are loaded.
  - Validation paths separate mount-time and write-time checks, which is important for understanding what corruptions are detected when.
