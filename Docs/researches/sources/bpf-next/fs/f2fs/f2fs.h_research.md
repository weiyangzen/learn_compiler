# Research: sources/bpf-next/fs/f2fs/f2fs.h

Source group: `group-003578-beaa61fc9651`
Grouped report: `Docs/researches/groups/group-003578-beaa61fc9651_research.md`

## `sources/bpf-next/fs/f2fs/f2fs.h`
- Purpose: central internal header for F2FS. It defines core enums, flags, feature bits, mount/checkpoint/discard/GC/compression policy constants, the main in-memory state structs (`f2fs_sb_info`, `f2fs_inode_info`, `f2fs_nm_info`, `f2fs_sm_info`), helper macros/inlines, and cross-module function prototypes for nearly every F2FS implementation unit.

- Important symbols/configuration:
  - Fault injection: `CONFIG_F2FS_FAULT_INJECTION`, `struct f2fs_fault_info`, `time_to_inject()`, `FAULT_*` enums. Many alloc/page/block helpers are wrapped so tests can force failures.
  - Mount/runtime policy: `enum f2fs_mount_opt`, `struct f2fs_mount_info`, `set_opt()/test_opt()`, feature bits `F2FS_FEATURE_*`, per-mode enums for GC, fsync, discard unit, memory mode, lookup mode, zoned allocation.
  - Core state: `struct f2fs_sb_info` is the filesystem-wide hub; it ties together node manager, segment manager, checkpoint state, device layout, IO queues, counters, GC/discard threads, sysfs, stats, compression, error tracking.
  - Per-inode state: `struct f2fs_inode_info` layers F2FS-specific flags, extents, inline-data/xattr state, atomic-write/COW state, compression metadata, quota hooks, and synchronization over `struct inode`.
  - Storage/accounting helpers: `inc_valid_block_count()`, `dec_valid_block_count()`, `inc_valid_node_count()`, page-count helpers, checkpoint flag helpers, block-address validation helpers, extent-cache helpers.
  - Inline-data/dentry layout: `MAX_INLINE_DATA`, `NR_INLINE_DENTRY`, `make_dentry_ptr_*()`, `inline_xattr_addr()`, `inline_data_addr()`.
  - Compression: `struct compress_ctx`, `struct decompress_io_ctx`, `set_compress_context()`, `f2fs_need_compress_data()`, plus many `#ifdef CONFIG_F2FS_FS_COMPRESSION` stubs/real declarations.
  - Page-private encoding: `PAGE_PRIVATE_*` bit layout and generated accessors encode F2FS metadata inside `folio->private`/`page->private`, mixing flags and non-pointer payload.

- Dependencies:
  - Heavy reliance on Linux VFS/MM/block infrastructure: `inode`, `folio`, `address_space`, `bio`, `block_device`, rwsems, completions, percpu counters, radix trees, workqueues, quota, fscrypt, fsverity.
  - Many helpers assume on-disk struct definitions/macros from other F2FS headers are already available, e.g. `struct f2fs_inode`, `struct f2fs_checkpoint`, `CUR_ADDRS_PER_INODE`, `F2FS_BLKSIZE`, `NEW_ADDR`, `CP_*_FLAG`.

- Integration role:
  - This header is the contract binding `file.c`, `inode.c`, `dir.c`, `node.c`, `segment.c`, `checkpoint.c`, `data.c`, `gc.c`, `recovery.c`, `inline.c`, `extent_cache.c`, `sysfs.c`, `compress.c`, and stats/debug code.
  - The bottom half is effectively the subsystem API surface: it exposes cross-file entry points and normalizes shared invariants via inline helpers instead of duplicating logic.

- Risks:
  - High invariant density: block/node/inode counters, checkpoint flags, and reserved-space logic must stay synchronized; subtle mistakes can trigger `SBI_NEED_FSCK` or silent accounting skew.
  - Concurrency complexity: many custom locks (`f2fs_rwsem`, `cp_rwsem`, `gc_lock`, per-inode semaphores) plus conditional unfair-reader behavior under `CONFIG_F2FS_UNFAIR_RWSEM`.
  - Conditional compilation changes behavior materially; compression, quota, zoned-device, stats, encryption, verity, and fault-injection paths all alter structure shape and helper semantics.
  - Page-private bit packing is fragile: misuse can corrupt either pointer-vs-bitmap interpretation or per-page state flags.
  - Inline helpers frequently mutate persistent state (`f2fs_mark_inode_dirty_sync()`, checkpoint flags, quota/block accounting), so they are not “cheap getters” in the usual sense.

- Study notes:
  - Read `struct f2fs_sb_info` first; it gives the subsystem map.
  - Then trace lifecycle helpers around checkpoint/accounting: `inc_valid_block_count()`, `inc_valid_node_count()`, `f2fs_i_blocks_write()`, `set_ckpt_flags()/clear_ckpt_flags()`.
  - For data path study, follow `struct dnode_of_data`, `struct f2fs_map_blocks`, `struct f2fs_io_info`, and the prototypes in `data.c`/`segment.c`.
  - For directory/name handling, focus on `struct f2fs_filename`, `struct f2fs_dentry_ptr`, and inline-dir sizing macros.
  - For feature-gated behavior, scan the `CONFIG_*` blocks first; they define which fields/helpers are real vs stubs.
