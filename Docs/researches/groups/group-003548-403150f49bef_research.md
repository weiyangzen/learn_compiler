## `sources/bpf-next/fs/btrfs/tree-mod-log.c`
Purpose: implements Btrfs tree modification logging so readers can reconstruct older logical views of internal tree blocks and roots while concurrent writers mutate extent/subvolume trees.

Important symbols/configuration: `tree_mod_elem` is the core log record keyed by `(logical, seq)` and carries op-specific payload for key removal/replacement, key moves, and root replacement. `btrfs_get_tree_mod_seq()` / `btrfs_put_tree_mod_seq()` manage active readers via `btrfs_seq_list`, toggling `BTRFS_FS_TREE_MOD_LOG_USERS` and garbage-collecting log entries older than the lowest active sequence. `tree_mod_dont_log()` and `tree_mod_need_log()` gate logging, notably skipping leaves and trees outside extent/subvolume ownership via `skip_eb_logging()`. Mutation entrypoints are `btrfs_tree_mod_log_insert_key()`, `_insert_move()`, `_insert_root()`, `_eb_copy()`, and `_free_eb()`. Read-side reconstruction is handled by `tree_mod_log_search*()`, `tree_mod_log_rewind()`, `btrfs_tree_mod_log_rewind()`, `btrfs_get_old_root()`, and `btrfs_old_root_level()`.

Dependencies: relies on `btrfs_fs_info` fields such as `tree_mod_log`, `tree_mod_seq`, `tree_mod_seq_list`, `tree_mod_log_lock`, and flags; extent-buffer accessors from `accessors.h`; tree IO helpers like `read_tree_block()`, `alloc_dummy_extent_buffer()`, `btrfs_clone_extent_buffer()`, and lock helpers. Uses kernel rbtree/list primitives and atomic counters.

Integration role: sits between tree mutation code and historical readers such as backref walkers/root lookups. Writers emit enough inverse operations that readers with a saved `time_seq` can clone or synthesize a node/root and replay changes backward to a stable prior state.

Risks: correctness depends on strict sequencing and lock discipline; many paths optimistically allocate before locking and then suppress allocation failures if logging became unnecessary. Rewind logic has many invariants (`BUG_ON`, `ASSERT`, `WARN_ON`) around slot bounds and move semantics; malformed or inconsistent logs can crash or warn. Search ordering is intentionally reversed on `logical`/`seq` comparisons, so it is easy to misread. `btrfs_get_old_root()` explicitly handles races where more log entries appear after reading a block.

Study notes: trace one full lifecycle: acquire seq, mutate node/root, search log by `(logical,time_seq)`, clone/synthesize buffer, then rewind inverse ops until sequence cutoff. Pay attention to special handling of `BTRFS_MOD_LOG_ROOT_REPLACE` and `BTRFS_MOD_LOG_KEY_REMOVE_WHILE_FREEING`, which drive reconstruction of older roots and emptied nodes.

## `sources/bpf-next/fs/btrfs/tree-mod-log.h`
Purpose: public interface for the tree modification log subsystem.

Important symbols/configuration: `struct btrfs_seq_list` represents a log user pinned at a sequence number; `BTRFS_SEQ_LIST_INIT` and `BTRFS_SEQ_LAST` support initialization and sentinel comparisons. `enum btrfs_mod_log_op` defines the replayable mutation types: key replace/add/remove, removal during free/move, move, and root replace.

Dependencies: forward-declares `extent_buffer`, `btrfs_fs_info`, and `btrfs_root`; consumers need Linux list support.

Integration role: exposes the logging API to mutation sites and the rewind API to readers needing historical tree state.

Risks: API users must correctly pair `btrfs_get_tree_mod_seq()` / `btrfs_put_tree_mod_seq()` and pass the right op kind for replay to remain valid.

Study notes: use this header to map callsites into two categories: write-side logging (`insert_*`, `free_eb`) and read-side reconstruction (`rewind`, `get_old_root`, `old_root_level`, `lowest_seq`).

## `sources/bpf-next/fs/btrfs/ulist.c`
Purpose: implements `ulist`, a small Btrfs utility container for unique `u64` keys plus optional `u64` aux data, optimized for insert/search uniqueness with simple iteration.

Important symbols/configuration: `ulist_init()`, `ulist_release()`, `ulist_reinit()`, `ulist_alloc()`, and `ulist_free()` manage lifecycle. Internally it uses an rbtree for uniqueness (`ulist_rbtree_search()`, `_insert()`, `_erase()`) and a linked list for iteration order. `ulist_prealloc()` stores one spare node to reduce allocation failure risk. `ulist_add()` delegates to `ulist_add_merge()`, which returns `1` on insert, `0` on already present, and `-ENOMEM` on failure. `ulist_del()` removes only when both `val` and `aux` match. `ulist_next()` supports enumeration while permitting concurrent additions by following the list.

Dependencies: Linux slab/list/rbtree APIs and `messages.h` for `ASSERT`/`BUG_ON`.

Integration role: generic helper for graph/tree traversals where revisiting the same logical address or object must be avoided without recursion; the comments explicitly frame Btrfs tree enumeration use.

Risks: no internal locking, so callers must serialize writers and readers appropriately. Iteration order is unspecified and not sorted. Duplicate `val` drops new `aux`, which matters if callers assume aux updates. Preallocation only covers one node.

Study notes: the design trades ordering guarantees for O(log n) uniqueness plus appendable enumeration. The rbtree comparator returns inverted signs relative to typical ascending code; that is harmless with the helper APIs but worth noticing.

## `sources/bpf-next/fs/btrfs/ulist.h`
Purpose: declares the `ulist` container and its iterator/add/remove API.

Important symbols/configuration: `struct ulist_iterator`, `struct ulist_node`, and `struct ulist` expose the minimal state shape. `ulist_add_merge_ptr()` adapts pointer aux data to the `u64` storage model, with a 32-bit special case using `uintptr_t` conversion. `ULIST_ITER_INIT()` resets iteration.

Dependencies: Linux types, list, and rbtree headers.

Integration role: reusable Btrfs-local uniqueness set abstraction for address- or ID-based traversals.

Risks: pointer aux conversion depends on architecture width; callers must pass initialized `old_aux` when using the 32-bit helper path.

Study notes: the header makes clear that only add/delete/enumerate are supported; there is no general update or stable-order traversal API.

## `sources/bpf-next/fs/btrfs/uuid-tree.c`
Purpose: manages the Btrfs UUID tree, which maps subvolume UUIDs and received UUIDs to subvolume IDs and supports creation, validation, cleanup, and initial population.

Important symbols/configuration: `btrfs_uuid_to_key()` encodes a 16-byte UUID into `btrfs_key.objectid/offset` and uses `type` as the key type. `btrfs_uuid_tree_lookup()` scans a matching item’s packed `u64` subvolume IDs. `btrfs_uuid_tree_add()` inserts a new item or extends an existing item by one `u64`; `btrfs_uuid_tree_remove()` removes one subid, deleting or shrinking the item. `btrfs_uuid_tree_check_overflow()` checks whether another subid would exceed leaf payload limits. `btrfs_check_uuid_tree_entry()` validates tree entries against live roots. `btrfs_uuid_tree_iterate()` walks the UUID tree and removes stale entries. `btrfs_uuid_scan_kthread()` scans the root tree and backfills UUID entries into the UUID tree in a background thread. `btrfs_create_uuid_tree()` creates the tree root and launches the scan thread.

Dependencies: heavy use of Btrfs tree/path/transaction APIs (`btrfs_search_slot`, `btrfs_insert_empty_item`, `btrfs_extend_item`, `btrfs_truncate_item`, `btrfs_next_item`, `btrfs_start_transaction`, `btrfs_end_transaction`, `btrfs_create_tree`, `btrfs_get_fs_root`). Also depends on UUID helpers and unaligned access helpers.

Integration role: provides the persistent reverse index for subvolume UUID ioctls/lookup behavior and maintenance logic after mount or tree creation.

Risks: UUID items are variable-length arrays of `u64`; misalignment or corruption is treated as warning plus failure/skip. Iteration/removal logic intentionally restarts searches after mutation, which is safe but easy to reason about incorrectly. `btrfs_uuid_scan_kthread()` opens and closes transactions repeatedly and must carefully handle fs-closing and semaphore release. Overflow checks only validate one more `u64` against current item size.

Study notes: the on-disk format is compact but non-normalized: one UUID/type key can map to multiple subvolume IDs in a single item. Follow the rescan path: create UUID tree, start kthread, scan `BTRFS_ROOT_ITEM_KEY` entries, insert `uuid` and `received_uuid` mappings, then set `BTRFS_FS_UPDATE_UUID_TREE_GEN` on success.

## `sources/bpf-next/fs/btrfs/uuid-tree.h`
Purpose: public declarations for UUID tree operations.

Important symbols/configuration: exposes add/remove/check-overflow/iterate/create/scan-kthread entrypoints. Types are intentionally narrow: callers provide raw UUID bytes, key `type`, and `subid`.

Dependencies: only forward-declares `btrfs_trans_handle` and `btrfs_fs_info`.

Integration role: boundary between generic Btrfs code and the UUID tree maintenance/query subsystem.

Risks: the header does not abstract key types, so callers must provide valid `BTRFS_UUID_KEY_*` values from elsewhere.

Study notes: the API separates transactional mutation (`add`, `remove`) from filesystem-wide maintenance (`iterate`, `create`, scan thread).

## `sources/bpf-next/fs/btrfs/verity.c`
Purpose: implements Btrfs support for `fs-verity`, including storage of verity descriptors and Merkle tree blocks in dedicated B-tree item types and wiring them into `struct fsverity_operations`.

Important symbols/configuration: `MERKLE_START_ALIGN` and `merkle_file_pos()` define the synthetic past-EOF cache location for Merkle pages. `drop_verity_items()` / `btrfs_drop_verity_items()` delete descriptor or Merkle items. `write_key_bytes()` and `read_key_bytes()` are generic helpers for chunked item IO, using 2 KiB inserts and sequential reads across leaves/items. `del_orphan()`, `rollback_verity()`, `finish_verity()`, `btrfs_begin_enable_verity()`, and `btrfs_end_enable_verity()` implement the enable-verity transaction/orphan/rollback protocol. `btrfs_get_verity_descriptor()` validates and returns the stored descriptor. `btrfs_read_merkle_tree_page()` populates page cache from `BTRFS_VERITY_MERKLE_ITEM_KEY` items. `btrfs_write_merkle_tree_block()` persists Merkle blocks. `btrfs_verityops` publishes the VFS hook table.

Dependencies: kernel fs-verity interfaces, page cache/folio APIs, Btrfs transactions/orphans/inode updates/item helpers, and the on-disk `btrfs_verity_descriptor_item` layout from other headers.

Integration role: bridges generic fs-verity enable/read flows with Btrfs-specific metadata storage. It preserves normal file `i_size` semantics by keeping verity metadata out of the file data stream while still caching Merkle pages via synthetic offsets.

Risks: error handling is subtle. Many operations open many single-item transactions; partial progress is cleaned up with orphan-based rollback, but rollback failures escalate to filesystem error handling. `btrfs_begin_enable_verity()` currently returns `0` unconditionally after ending the transaction, even if `btrfs_orphan_add()` failed, which is notable. Descriptor validation only checks reserved fields and `INT_MAX` size bound. Merkle caching must avoid overflow in past-EOF index math.

Study notes: the most important conceptual split is storage vs caching: descriptor/Merkle bytes live in B-tree items, but Merkle pages are cached in the inode mapping beyond EOF because fs-verity expects page-based access. Read the enable flow in order: cleanup old items, add orphan + in-progress bit, stream Merkle blocks, write descriptor, set inode RO verity flag, clear orphan/in-progress, set fs compat RO bit.

## `sources/bpf-next/fs/btrfs/verity.h`
Purpose: declares the fs-verity-facing Btrfs interface and provides stubs when `CONFIG_FS_VERITY` is disabled.

Important symbols/configuration: under `CONFIG_FS_VERITY`, exports `btrfs_verityops`, `btrfs_drop_verity_items()`, and `btrfs_get_verity_descriptor()`. Without fs-verity, it returns success for drop and `-EPERM` for descriptor reads.

Dependencies: `linux/fsverity.h` only in enabled builds; otherwise `linux/errno.h`.

Integration role: compile-time feature gate that lets the rest of Btrfs call verity helpers without scattering `#ifdef`s.

Risks: disabled-build stubs intentionally change behavior: callers may see silent no-op cleanup and permission failure on descriptor queries.

Study notes: this header is the switch point for whether `fs/verity` integration exists at all in the build; useful when tracking callsites that must compile in both configurations.
