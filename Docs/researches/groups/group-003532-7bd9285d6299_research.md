## `sources/bpf-next/fs/btrfs/delalloc-space.c`
- Purpose: implements Btrfs delalloc reservation/accounting for data and metadata. The file-level comment is the key model: data flows through `bytes_may_use -> bytes_reserved -> bytes_used`, while metadata is tracked per-inode through `outstanding_extents`, `csum_bytes`, and `inode->block_rsv`.
- Important symbols: `btrfs_check_data_free_space()`, `btrfs_free_reserved_data_space*()`, `btrfs_delalloc_reserve_metadata()`, `btrfs_delalloc_release_metadata()`, `btrfs_delalloc_release_extents()`, `btrfs_delalloc_shrink_extents()`, `btrfs_delalloc_reserve_space()`. `data_sinfo_for_inode()` special-cases zoned data relocation roots; `calc_inode_reservations()` and `btrfs_calculate_inode_block_rsv_size()` are the metadata sizing core.
- Dependencies/integration/risks: depends on `space-info`, `block-rsv`, qgroup APIs, inode flags, and extent sizing helpers. Call order matters: metadata reservation updates inode counters before adding bytes to `block_rsv` to avoid races with ordered completion. Main risks are mismatched aligned lengths, wrong `qgroup_free` choice on release, and failing to pair reserve/release/extents transitions, which would skew ENOSPC/qgroup accounting.

## `sources/bpf-next/fs/btrfs/delalloc-space.h`
- Purpose: public interface for delalloc data/meta reservation helpers used by buffered/direct/prealloc write paths.
- Important symbols: exports the reserve/free/release API surface, notably `btrfs_check_data_free_space()`, `btrfs_delalloc_reserve_space()`, `btrfs_delalloc_reserve_metadata()`, `btrfs_delalloc_release_extents()`, and `btrfs_delalloc_shrink_extents()`.
- Integration/study notes: minimal header with forward declarations only; the meaningful contract is sequencing and ownership of `struct extent_changeset *reserved`. Readers should pair this header with `delalloc-space.c` comments, because behavior is lifecycle-heavy rather than type-heavy.

## `sources/bpf-next/fs/btrfs/delayed-inode.c`
- Purpose: manages deferred inode-item and directory-index updates in memory, batching them until transaction commit or async worker flush. It covers delayed node lifecycle, delayed dir index insert/delete trees, inode item updates, readdir/logging views, and cleanup paths.
- Important symbols: node lifecycle via `btrfs_get_delayed_node()`, `btrfs_get_or_create_delayed_node()`, `btrfs_release_delayed_node()`, list scheduling via `btrfs_queue_delayed_node()`, flush via `__btrfs_run_delayed_items()` / `btrfs_async_run_delayed_root()`, directory ops via `btrfs_insert_delayed_dir_index()` / `btrfs_delete_delayed_dir_index()`, inode update via `btrfs_delayed_update_inode()` / `__btrfs_update_delayed_inode()`.
- Dependencies/integration/risks: depends on xarray lookup/storage, rbtrees for per-node insert/delete items, delayed block reserve/qgroup metadata accounting, transaction joining, and directory item encoding. Concurrency is the main complexity: refcounts plus optional debug ref tracking, `delayed_root.lock` vs `node->mutex`, and special release paths that intentionally avoid requeueing during readdir/logging. Risks are leaked reservations (`bytes_reserved`, `index_item_leaves`), stale xarray/inode cache interactions, and partial async failure semantics where failed delayed items remain queued for retry.

## `sources/bpf-next/fs/btrfs/delayed-inode.h`
- Purpose: declares delayed inode/data structures and APIs for deferred inode and dir-index work.
- Important symbols/config: `struct btrfs_delayed_node` holds inode identity, queued inode item image, insertion/deletion rbtrees, reservation state, batching state for dir indexes, refcounting, and debug trackers; `struct btrfs_delayed_item` holds one delayed dir index operation plus logging/readdir linkage. Flag bits `BTRFS_DELAYED_NODE_IN_LIST`, `BTRFS_DELAYED_NODE_INODE_DIRTY`, and `BTRFS_DELAYED_NODE_DEL_IREF` drive state transitions.
- Integration/study notes: debug-only ref tracking wrappers are compiled behind `CONFIG_BTRFS_DEBUG` and the `REF_TRACKER` mount option. This header is useful for understanding invariants such as “insertion items reserve per-leaf metadata, deletion items reserve per-item metadata” and why multiple list heads exist on the same item/node.

## `sources/bpf-next/fs/btrfs/delayed-ref.c`
- Purpose: implements delayed extent backref processing and reservation management. It buffers extent reference changes in per-bytenr heads plus per-ref rbtrees so extent-tree updates can be merged and flushed later.
- Important symbols: reservation side `btrfs_delayed_refs_rsv_release()`, `btrfs_update_delayed_refs_rsv()`, `btrfs_delayed_refs_rsv_refill()`; ref storage/merge side `add_delayed_ref()`, `add_delayed_ref_head()`, `insert_delayed_ref()`, `btrfs_merge_delayed_refs()`, `btrfs_select_ref_head()`, `btrfs_select_delayed_ref()`, `btrfs_destroy_delayed_refs()`. Comparison helpers `comp_refs()`/`tree_insert()` define rbtree identity.
- Dependencies/integration/risks: integrates with qgroup extent tracing, transaction-local delayed reserve, global delayed refs reserve, tree-mod-log sequencing, and block-group accounting for reserved-but-not-inserted extents. Key risk areas are sequence-sensitive merge rules, special handling for `BTRFS_ADD_DELAYED_EXTENT` via `must_insert_reserved`, and cleanup on abort where reserved bytes may need to become pinned bytes. The zoned reservation cap check is another visible policy hook.

## `sources/bpf-next/fs/btrfs/delayed-ref.h`
- Purpose: declares delayed ref structures, enums, helpers, and reservation APIs for extent backref deferral.
- Important symbols/config: `enum btrfs_delayed_ref_action`, `struct btrfs_delayed_ref_node`, `struct btrfs_delayed_ref_head`, `struct btrfs_delayed_ref_root`, and user-facing helper `struct btrfs_ref`. Inline helpers `btrfs_calc_delayed_ref_bytes()`, `btrfs_calc_delayed_ref_csum_bytes()`, `btrfs_ref_type()`, `btrfs_delayed_ref_owner()`, and `btrfs_delayed_ref_offset()` encode key accounting and key-type selection rules.
- Integration/study notes: the xarray keying rule is explicit here: bytenr is shifted by `sectorsize_bits`, which matters for 32-bit platforms and density. This header is the best place to learn semantic distinctions between `ref_mod`, `total_ref_mod`, `must_insert_reserved`, `processing`, and `tracked`.

## `sources/bpf-next/fs/btrfs/dev-replace.c`
- Purpose: implements online device replacement. It coordinates persistent replace state, target device initialization, copy-via-scrub, write duplication, final device swap, cancel/suspend/resume, and zoned block-group copy markers.
- Important symbols: startup/state load `btrfs_init_dev_replace()`, target setup `btrfs_init_dev_replace_tgtdev()`, persistent item flush `btrfs_run_dev_replace()`, replace control `btrfs_dev_replace_start()`, `btrfs_dev_replace_cancel()`, `btrfs_resume_dev_replace_async()`, worker `btrfs_dev_replace_kthread()`, and finishing logic `btrfs_dev_replace_finishing()`. `mark_block_group_to_copy()` / `btrfs_finish_block_group_to_copy()` are zoned-specific helpers; `btrfs_dev_replace_update_device_in_mapping_tree()` rewrites active chunk maps.
- Dependencies/integration/risks: depends on scrub, device list/mapping tree/chunk mutexes, transaction commits for persisted state, sysfs, zoned checks, and bio blocking through `bio_counter`. The highest-risk path is finishing: it commits outstanding IO, blocks bios, updates mapping tree/device IDs/UUIDs, and removes the source device under multiple locks. Error paths are intricate, especially when state exists on disk but source/target devices are missing or when scrub fails mid-operation.

## `sources/bpf-next/fs/btrfs/dev-replace.h`
- Purpose: public API for device-replace lifecycle and coordination with IO paths.
- Important symbols: control/status entry points, `btrfs_finish_block_group_to_copy()`, and bio gating helpers `btrfs_bio_counter_inc_blocked()` / `btrfs_bio_counter_sub()`.
- Integration/study notes: very small header; most semantics live in `dev-replace.c`. The visible contract is that unrelated IO code can participate in replace blocking through the bio counter and ongoing-state predicate.

## `sources/bpf-next/fs/btrfs/dir-item.c`
- Purpose: implements directory item/xattr insertion, lookup, collision checks, deletion, and delayed dir-index insertion hookup.
- Important symbols: `insert_with_overflow()` handles hashed-item collision packing; `btrfs_insert_dir_item()` inserts the main `DIR_ITEM` and, except in the tree root, queues `btrfs_insert_delayed_dir_index()` for the `DIR_INDEX`; lookups are `btrfs_lookup_dir_item()`, `btrfs_lookup_dir_index_item()`, `btrfs_search_dir_index_item()`, `btrfs_lookup_xattr()`, and name scan helper `btrfs_match_dir_item_name()`. `btrfs_delete_one_dir_name()` handles sub-item removal inside a packed item.
- Dependencies/integration/risks: depends on B-tree slot operations, extent-buffer accessors, crc32c hashing, and delayed-inode machinery for secondary directory indexes. Collision behavior is important: same hash can pack multiple names in one item, and `btrfs_check_dir_item_collision()` distinguishes “name exists” from “hash bucket too full to extend”. The delayed index path means directory mutation is split between immediate tree updates and deferred index maintenance.

## `sources/bpf-next/fs/btrfs/dir-item.h`
- Purpose: declares directory/xattr item helpers and the name hash function.
- Important symbols: lookup/insert/delete APIs plus inline `btrfs_name_hash()` using `crc32c((u32)~1, name, len)`.
- Study notes: this header is mostly a narrow ABI surface; the only embedded policy is the directory hash choice. It is useful when tracing callers that distinguish `DIR_ITEM`, `DIR_INDEX`, and `XATTR_ITEM` operations.

## `sources/bpf-next/fs/btrfs/direct-io.c`
- Purpose: implements Btrfs direct I/O read/write on top of iomap, including extent locking, pre-write reservation, NOCOW/COW selection, ordered extent management, bio submission, and fallback to buffered IO.
- Important symbols: lock/setup path `lock_extent_direct()`, mapping callbacks `btrfs_dio_iomap_begin()` / `btrfs_dio_iomap_end()`, write allocation helpers `btrfs_get_blocks_direct_write()`, `btrfs_new_extent_direct()`, `btrfs_create_dio_extent()`, bio completion `btrfs_dio_end_io()`, submission `btrfs_dio_submit_io()`, and user-visible entry points `btrfs_direct_write()` / `btrfs_direct_read()`.
- Dependencies/integration/risks: tightly integrated with `delalloc-space` reservations, ordered extents, extent maps, NOCOW checks, iomap DIO, and pagecache invalidation/writeback. Visible policy restrictions are important: direct write falls back for checksummed inodes, non-RAID0/non-SINGLE data profiles, compression/inline extents, and several NOWAIT/mmap alias cases. Main risks are deadlock avoidance around page faults/ordered extents, partial DIO handling with ordered extent splitting, and correctness of reserve/release on mixed NOCOW/COW paths.

## `sources/bpf-next/fs/btrfs/direct-io.h`
- Purpose: declares DIO init/teardown and read/write entry points.
- Important symbols: `btrfs_init_dio()`, `btrfs_destroy_dio()`, `btrfs_direct_write()`, `btrfs_direct_read()`.
- Integration/study notes: minimal header; all substantive behavior lives in `direct-io.c`. It marks DIO as a separate subsystem with explicit bioset lifecycle rather than purely static helpers.
