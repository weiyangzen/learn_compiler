# Research: sources/bpf-next/fs/btrfs/inode.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/fs/btrfs/inode.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/fs/btrfs/inode.c/chunk-386e8596108f-00001-of-00002_research.md` |
| 2 | 262144-317104 | `Docs/researches/chunks/sources/bpf-next/fs/btrfs/inode.c/chunk-386e8596108f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-386e8596108f-00001-of-00002`

## `sources/bpf-next/fs/btrfs/inode.c`

Partial view of Btrfs inode implementation covering inode lifecycle, delayed allocation writeback, COW/NOCOW handling, checksum verification, truncation, directory operations, subvolume deletion, inode lookup/creation, and rename setup.

**Purpose**

This file is a major VFS integration point for Btrfs inode behavior. The visible portion implements:

- inode locking/unlocking helpers
- delayed allocation accounting and writeback dispatch
- inline, compressed, COW, NOCOW, and prealloc extent write paths
- ordered extent completion and checksum insertion
- inode read/update/create/evict/destruction paths
- orphan item handling and cleanup
- directory lookup/readdir/link/unlink/rmdir logic
- subvolume deletion and subvolume directory handling
- truncate, file expansion, folio invalidation/release, and page-cache consistency

**Important Symbols And Structures**

- `struct btrfs_iget_args`: inode lookup key: inode number plus root.
- `struct btrfs_rename_ctx`: carries directory index during unlink/rename flows.
- `struct data_reloc_warn`: context for resolving checksum errors during data relocation.
- `struct async_extent`, `struct async_chunk`, `struct async_cow`: async compression/writeback work tracking.
- `struct can_nocow_file_extent_args`: input/output contract for NOCOW eligibility checks.
- `struct btrfs_writepage_fixup`: async worker context for dirty folios that were marked outside normal Btrfs write paths.
- `struct dir_entry`: packed readdir buffer entry used to avoid calling `dir_emit()` while holding tree locks.

Important functions visible here include:

- `btrfs_inode_lock()` / `btrfs_inode_unlock()`: inode `i_rwsem` and optional mmap lock wrapper.
- `btrfs_run_delalloc_range()`: top-level delayed allocation dispatcher choosing inline, NOCOW, compressed, zoned COW, or regular COW.
- `cow_file_range()`, `cow_one_range()`: allocate new extents and create ordered extents for COW writeback.
- `run_delalloc_nocow()`, `can_nocow_file_extent()`, `can_nocow_extent()`: validate and execute NOCOW/prealloc writes.
- `run_delalloc_inline()` / `__cow_file_range_inline()` / `insert_inline_extent()`: inline extent write path.
- `compress_file_range()` / `submit_compressed_extents()`: async compression and ordered compressed writeback submission.
- `btrfs_finish_one_ordered()` / `btrfs_finish_ordered_io()`: complete ordered extents, update metadata, insert checksums, release reservations.
- `btrfs_data_csum_ok()` and checksum helpers: verify read data checksums and zero corrupted sectors.
- `btrfs_set_extent_delalloc()`, `btrfs_set_delalloc_extent()`, `btrfs_clear_delalloc_extent()`: delayed allocation extent-state and quota/accounting hooks.
- `btrfs_read_locked_inode()`, `btrfs_iget()`, `btrfs_iget_path()`: inode materialization from B-tree metadata.
- `btrfs_create_new_inode()`, `btrfs_create_common()`, `btrfs_create()`, `btrfs_mknod()`, `btrfs_mkdir()`: inode creation.
- `btrfs_unlink_inode()`, `btrfs_unlink()`, `btrfs_rmdir()`: unlink and directory removal.
- `btrfs_delete_subvolume()`, `btrfs_unlink_subvol()`, `may_destroy_subvol()`: subvolume deletion safety and metadata updates.
- `btrfs_lookup_dentry()`, `btrfs_lookup()`, `fixup_tree_root_location()`: directory lookup and subvolume-root crossing.
- `btrfs_truncate_block()`, `btrfs_cont_expand()`, `btrfs_setsize()`, `btrfs_truncate()`: size changes and block zeroing.
- `btrfs_invalidate_folio()`, `btrfs_release_folio()`, `btrfs_migrate_folio()`: folio lifecycle hooks.
- `btrfs_alloc_inode()`, `btrfs_destroy_inode()`, `btrfs_evict_inode()`, `btrfs_free_inode()`: inode allocation and teardown.
- `btrfs_rename()` / `btrfs_rename_exchange()`: rename transaction setup and logging coordination; visible chunk cuts off before the end of `btrfs_rename2()`.

**Dependencies And Integration**

This code depends heavily on Btrfs internal subsystems:

- B-tree item access and mutation: `ctree.h`, `accessors.h`, `inode-item.h`, `file-item.h`, `dir-item.h`
- extent maps and extent state trees: `extent-tree.h`, `ordered-data.h`
- delayed allocation and metadata reservations: `delalloc-space.h`, `space-info.h`, `block-group.h`
- transactions and delayed inode items: `transaction.h`, `delayed-inode.h`
- checksums, compression, and bios: `bio.h`, `compression.h`
- subvolumes, roots, UUID tree, orphan items: `root-tree.h`, `uuid-tree.h`, `orphan.h`
- relocation and backrefs: `relocation.h`, `backref.h`
- qgroups: `qgroup.h`
- fscrypt, POSIX ACLs, xattrs, LSM security xattrs via kernel APIs and Btrfs wrappers.

VFS-facing integration appears through inode/file/address-space operations, though operation tables are only forward-declared in this chunk. The code assigns `i_op`, `i_fop`, and `a_ops` during inode read/create paths.

**Behavioral Notes**

Delayed allocation is the central writeback path. `btrfs_run_delalloc_range()` first tries inline extents for small offset-zero writes, then NOCOW if inode flags allow it, then async compression if applicable, then regular COW. Zoned filesystems force writeback through `run_delalloc_cow()`.

Inline extents are tightly constrained: offset must be zero, data must fit within page, sector, mount `max_inline`, and Btrfs maximum inline size limits, and encrypted files are excluded.

NOCOW eligibility is conservative. It rejects inline extents, regular extents without `NODATACOW`, shared extents, old extents predating snapshots, explicit holes, compressed/encrypted/encoded extents, ranges with checksums, and readonly block groups.

Ordered extents are the bridge between submitted IO and metadata updates. Completion inserts file extent items, raid extents, checksums, updates inode metadata, clears delalloc state, and releases reservations. Error paths mark mapping errors, drop extent maps, free reserved extents, and handle qgroup reservation cleanup.

Directory operations use Btrfs dir items and dir index items. Readdir stages entries into a page-sized buffer before calling `dir_emit()` to avoid faulting while holding B-tree locks.

Subvolume deletion is special-cased through root references and orphan items. Deletion is blocked for default subvolumes, subvolumes with active send, and subvolumes with active swapfiles. Extent tree v2 snapshot deletion is explicitly rejected in `btrfs_rmdir()`.

**Risks And Fragile Areas**

- Error-path accounting is highly sensitive. Many paths distinguish data reservation, metadata reservation, qgroup reservation, ordered extent cleanup, and extent-state cleanup.
- Lock ordering is critical: inode locks, extent locks, transaction joins, delayed inode mutexes, log transaction pins, subvolume semaphores, and block group locks interact.
- Folio invalidation and writeback races are explicitly handled with writeback waits and subpage spinlock synchronization.
- NOCOW fallback to COW must repair reservation accounting, especially for `EXTENT_NORESERVE`, free-space inodes, and data relocation roots.
- Data relocation and zoned filesystem cases impose stricter extent size and ordering assumptions.
- Rename and exchange operations pin log transactions to avoid replay states where directory entries disappear after crash recovery.
- Orphan cleanup intentionally handles old-kernel leftovers and incomplete fsverity metadata, so changes here risk mount-time recovery behavior.

**Study Notes**

Start with `btrfs_run_delalloc_range()` to understand the writeback decision tree. Then follow each branch: inline, NOCOW, compressed, and COW.

For metadata consistency, study `btrfs_finish_one_ordered()` together with `insert_ordered_extent_file_extent()` and `insert_reserved_file_extent()`. That is where IO completion becomes persistent B-tree state.

For inode lifecycle, trace `btrfs_iget()` → `btrfs_read_locked_inode()` and `btrfs_create_new_inode()` → `btrfs_add_link()`. For deletion, pair `btrfs_unlink_inode()`/`btrfs_rmdir()` with `btrfs_evict_inode()` and orphan cleanup.

For ABI/binary-tooling relevance, note the on-disk item writers/readers: `fill_inode_item()`, `insert_inline_extent()`, `insert_reserved_file_extent()`, dir item lookups, inode refs, root refs, and checksum insertion. These encode or interpret Btrfs disk-format structures and are important for compatibility analysis.

### Chunk 2: `chunk-386e8596108f-00002-of-00002`

## Partial Chunk: `sources/bpf-next/fs/btrfs/inode.c`

This chunk covers late `inode.c` behavior for Btrfs VFS integration: rename dispatch, delayed allocation flushing, symlink/tmpfile creation, preallocation, encoded I/O, swapfile activation, inode accounting helpers, and final VFS operation tables.

Important symbols include `btrfs_rename2`, `start_delalloc_inodes`, `btrfs_start_delalloc_snapshot`, `btrfs_start_delalloc_roots`, `btrfs_symlink`, `btrfs_prealloc_file_range*`, `btrfs_permission`, `btrfs_tmpfile`, encoded read/write helpers, swapfile activation helpers under `CONFIG_SWAP`, and the operation tables `btrfs_dir_inode_operations`, `btrfs_dir_file_operations`, `btrfs_aops`, `btrfs_file_inode_operations`, `btrfs_special_inode_operations`, and `btrfs_symlink_inode_operations`.

The delayed allocation path walks per-root and per-fs delalloc inode/root lists under mutex/spinlock protection, optionally queues async flush work on `fs_info->flush_workers`, and uses `filemap_flush()`/`filemap_flush_nr()` to push dirty pages. Snapshot flushing marks `BTRFS_INODE_SNAPSHOT_FLUSH`; reclaim-context flushing skips inodes marked `BTRFS_INODE_NO_DELALLOC_FLUSH`. Risk areas are list splicing under locks, inode lifetime via `igrab()`/`iput()` or delayed iput, and ensuring spliced entries are restored on early exit.

`btrfs_symlink` creates symlinks as uncompressed inline extents. It validates the target length against `BTRFS_MAX_INLINE_DATA_SIZE()` and sector size, allocates a new inode, prepares inode metadata, starts a transaction with one extra item for inline data, inserts a `BTRFS_EXTENT_DATA_KEY`, fills a `BTRFS_FILE_EXTENT_INLINE` item, writes the link body into the extent buffer, then instantiates the dentry. Study point: symlink contents are stored through normal Btrfs extent item machinery rather than page cache data blocks.

Preallocation is handled by `insert_prealloc_file_extent` and `__btrfs_prealloc_file_range`. The code reserves extents, releases qgroup data reservations, inserts `BTRFS_FILE_EXTENT_PREALLOC` records, updates extent maps with `EXTENT_FLAG_PREALLOC`, updates ctime/version/size where appropriate, and updates the inode in a transaction. It carefully decrements block group reservations after the file extent is inserted to avoid relocation races. Risks include qgroup reservation leaks, transaction abort paths, and keeping reserved data-space cleanup aligned with `clear_offset`.

`btrfs_permission` rejects writes to readonly roots or readonly Btrfs inodes for regular files, directories, and symlinks before falling back to `generic_permission`. `btrfs_tmpfile` creates an orphan tmpfile inode, uses normal new-inode transaction setup, then calls `d_tmpfile()` and marks the inode dirty; it temporarily sets link count to 1 because `d_tmpfile()` warns on zero.

Encoded I/O support maps Btrfs compression formats to encoded I/O API values, including sector-size-specific LZO variants. `btrfs_encoded_read` locks the inode and extent range, waits for ordered extents unless `IOCB_NOWAIT`, resolves the extent map, and handles holes, inline extents, compressed extents, and regular extents differently. Inline reads copy data from an extent item. Regular encoded reads allocate pages and submit bios via `btrfs_encoded_read_regular_fill_pages`, supporting sync and io_uring completion through `btrfs_encoded_read_private`. `btrfs_do_encoded_write` validates compressed encoded writes, rejects unsupported encryption and NODATASUM files, checks alignment and size constraints, builds a compressed bio, invalidates cached pages, reserves data/qgroup/metadata, optionally writes inline compressed data, otherwise reserves an extent and submits compressed writeback.

Swapfile support is conditional on `CONFIG_SWAP`. Activation enforces strict constraints: no compression, NODATACOW and NODATASUM required, no holes, no inline extents, no shared/COW extents, single data profile, and all extents on one device. It uses exclusive-operation protection, snapshot locking, root swapfile counters, block group/device pins in an rb-tree, and reports physical swap extents via `add_swap_extent`. Deactivation frees pins and decrements the root swapfile counter. The `#else` path disables activation with `-EOPNOTSUPP`.

The final operation tables integrate this inode implementation with the VFS. Directory operations wire create/link/unlink/mkdir/rmdir/rename/symlink/tmpfile and ACL/xattr/fileattr hooks. Address-space operations wire read/write/readahead/invalidate/launder/release/migrate/dirty/error handling and swap activation/deactivation. Notably, the comment explains why Btrfs does not expose `.bmap`: logical addresses are unsuitable for direct swap I/O and may change due to COW.

Study notes: this chunk is a dense map of Btrfs’ boundary with the Linux VFS. Pay special attention to lock ordering, extent locking versus inode locking, transaction lifetime, qgroup/data/metadata reservation pairing, and how Btrfs refuses unsafe direct mappings such as generic `bmap` while implementing its own constrained swapfile activation path.
