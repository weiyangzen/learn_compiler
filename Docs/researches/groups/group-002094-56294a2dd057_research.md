## `sources/bpf-next/drivers/md/md.h`
- Purpose: central internal header for Linux MD/RAID. It defines the core in-memory state for arrays (`struct mddev`), member devices (`struct md_rdev`), personalities (`struct md_personality`), sync threads, sysfs glue, and many helper APIs/macros shared across MD implementations.
- Important symbols/configuration: `enum sync_action`, `enum mddev_flags`, `enum recovery_flags`, `enum flag_bits`, `struct md_rdev`, `struct mddev`, `struct md_personality`, `struct md_thread`, and helpers like `reshape_interrupted()`, `mddev_lock()`, `rdev_blocked()`, `mddev_is_clustered()`. `MD_FAILFAST`, `MaxSector`, and `NR_RAID_BIOS` are global policy constants.
- Dependencies: heavy kernel block layer integration (`blkdev`, `bio`, `gendisk`, queue limits, block tracepoints), badblocks tracking, sysfs/kobject/kernfs, workqueues, timers, and MD userspace ABI constants from `md_u.h`.
- Integration role: this is the contract boundary between generic MD core and RAID personalities/bitmap/cluster submodules. Function pointers in `struct md_personality` let raid1/raid5/etc plug into common lifecycle, error handling, sync, reshape, and request routing.
- Risks: many state bits are interdependent rather than strongly typed; correctness depends on lock ordering (`reconfig_mutex`, `open_mutex`, `lock`) and atomic/bitflag conventions. Inline helpers like `sysfs_link_rdev()` and `mddev_check_write_zeroes()` assume object lifetime and queue availability are already valid.
- Study notes: follow `mddev->recovery`, `last_sync_action`, and `reshape_position` together; those encode most sync/reshape state. `md_rdev.flags` and `mddev.flags` are separate domains. `mddev_suspend_and_lock*()` wrappers show the expected suspend/reconfig sequencing.

## `sources/bpf-next/drivers/md/persistent-data/Kconfig`
- Purpose: build switch for the device-mapper persistent metadata library.
- Important symbols/configuration: `CONFIG_DM_PERSISTENT_DATA` is `tristate`, depends on `BLK_DEV_DM`, and selects `CRC32` plus `DM_BUFIO`.
- Dependencies: ties the library to device-mapper and bufio-backed metadata IO; checksum support is mandatory.
- Integration role: enables the reusable metadata primitives used by DM targets such as thin provisioning.
- Risks: no extra feature toggles here; all behavior differences are compiled into the library code rather than exposed as Kconfig options.
- Study notes: `DM_BUFIO` and CRC selection explain why block management code is built around bufio clients and validator checksums.

## `sources/bpf-next/drivers/md/persistent-data/Makefile`
- Purpose: object composition for the `dm-persistent-data` module/library.
- Important symbols/configuration: `dm-persistent-data-objs` aggregates array, bitset, block manager, space map, transaction manager, and btree implementation files.
- Dependencies: build output depends entirely on `CONFIG_DM_PERSISTENT_DATA`.
- Integration role: shows the internal layering: low-level block manager and space maps under transaction manager, then btree/array/bitset abstractions on top.
- Risks: file order is not semantic, but the list is a useful inventory of the subsystem surface visible in this prompt.
- Study notes: missing from this subset are `dm-space-map.h` consumers and any superblock-format code; this library is meant to be embedded by other DM targets.

## `sources/bpf-next/drivers/md/persistent-data/dm-array.c`
- Purpose: immutable persistent array abstraction implemented as a fully populated 1-level btree whose leaf values are block numbers of packed array blocks.
- Important symbols/configuration: `struct array_block`, `array_validator`, `dm_array_info_init()`, `dm_array_resize()`, `dm_array_new()`, `dm_array_get_value()`, `dm_array_set_value()`, `dm_array_walk()`, and cursor helpers. `calc_max_entries()` derives packing density from metadata block size and element size.
- Dependencies: uses `dm_btree_*` for indexing, `dm_tm_*` for block allocation/shadowing/refcounting, and `dm_btree_value_type` callbacks for value-level inc/dec/equality semantics.
- Integration role: sits above the generic btree and below higher-level helpers like `dm-bitset`; it provides copy-on-write array mutation while preserving transaction immutability.
- Risks: correctness relies on value-type callbacks being appropriate for on-disk values. `trim_ablock()` calls `vt->dec()` starting from `new_nr - 1`; callers must avoid impossible shrink-to-negative cases. Shadow/reinsert logic is subtle because block refcounts and btree overwrites interact.
- Study notes: resizing is the key algorithm here. Growth may extend a partial tail, add full blocks, then add a final partial block; shrink may drop whole blocks then trim the last block. `block_inc/block_dec` make the btree treat array-block references like refcounted values.

## `sources/bpf-next/drivers/md/persistent-data/dm-array.h`
- Purpose: public interface and usage contract for persistent arrays.
- Important symbols/configuration: `struct dm_array_info`, `value_fn`, `struct dm_array_cursor`, and APIs for empty/new/resize/get/set/walk/cursor iteration.
- Dependencies: built on `dm-btree.h`; callers provide a `dm_transaction_manager` and a `dm_btree_value_type` describing element semantics.
- Integration role: exposes a simpler indexed abstraction over the lower-level btree while preserving immutable transactional updates.
- Risks: array length is not stored accessibly in the structure; callers must persist size separately. All values are on-disk little-endian payloads, and update APIs expect blessed disk-format data.
- Study notes: the header documents intended lifecycle well. Cursor APIs are for efficient ordered scans, especially when coordinating parallel structures.

## `sources/bpf-next/drivers/md/persistent-data/dm-bitset.c`
- Purpose: persistent bitset wrapper over `dm_array`, storing 64 bits per array entry with a one-word mutable cache.
- Important symbols/configuration: `BITS_PER_ARRAY_ENTRY`, `bitset_bvt`, `dm_disk_bitset_init()`, `dm_bitset_new/resize/flush/set/clear/test`, and bitset cursor helpers.
- Dependencies: reuses `dm_array` for storage and copy-on-write updates; relies on kernel bit operations over a cached `uint64_t`.
- Integration role: offers a specialized compact structure for boolean metadata, trading exact bounds checking on the final partial word for simpler storage.
- Risks: the header warning is real: out-of-range bits inside the last stored 64-bit word are not detected. Read operations can force cache flushes and thus change root identity. Mutations are not durable until `dm_bitset_flush()` or an operation that flushes the cached word.
- Study notes: `get_array_entry()` is the core cache-coherency path. `new_root` outputs matter even for reads because switching array words may flush dirty cached state.

## `sources/bpf-next/drivers/md/persistent-data/dm-bitset.h`
- Purpose: API contract for the disk bitset wrapper.
- Important symbols/configuration: `struct dm_disk_bitset`, `bit_value_fn`, `struct dm_bitset_cursor`, and the note that callers must track bitset size separately.
- Dependencies: directly layered on `dm-array.h`.
- Integration role: packages a reusable bitset primitive for DM metadata users that need persistent boolean state with transactional copy-on-write semantics.
- Risks: API shape exposes cache side effects: `test_bit` also returns `new_root`. Misusing cursors without flushing pending updates can yield stale iteration.
- Study notes: unlike `dm_array_info`, `dm_disk_bitset` contains instance state and should not be shared across unrelated bitsets.

## `sources/bpf-next/drivers/md/persistent-data/dm-block-manager.c`
- Purpose: block cache/locking/validation layer over `dm-bufio`; it turns cached metadata blocks into validated read/write locked `dm_block` objects.
- Important symbols/configuration: `struct dm_block_manager`, `struct buffer_aux`, `dm_bm_read_lock/write_lock/write_lock_zero/unlock/flush`, validators, checksum helper, and optional `CONFIG_DM_DEBUG_BLOCK_MANAGER_LOCKING` custom lock implementation.
- Dependencies: `dm-bufio`, `crc32c`, kernel locking/task APIs, validator callbacks supplied by higher layers.
- Integration role: foundational metadata IO primitive used by the transaction manager. Validators let upper layers define block formats and integrity checks.
- Risks: validator consistency is strict; reusing a block with a different validator returns `-EINVAL`. Read-only mode hard-fails writes/flushes. Debug locking path only allows `MAX_HOLDERS` readers and detects recursion; production path compiles to no-op wrappers around bufio locking assumptions.
- Study notes: `dm_block_manager_write_callback()` is where checksums/block numbers are finalized before writeback. `dm_bm_validate_buffer()` caches the validator in aux data after first successful check.

## `sources/bpf-next/drivers/md/persistent-data/dm-block-manager.h`
- Purpose: public block manager API and validator contract.
- Important symbols/configuration: `dm_block_t`, opaque `struct dm_block`, `struct dm_block_validator`, lock APIs, flush/prefetch, read-only mode, and checksum helper.
- Dependencies: callers must supply block devices and validators; the implementation hides bufio specifics.
- Integration role: this is the lowest exposed API in the persistent-data stack. Everything above it manipulates `dm_block` objects rather than raw bios.
- Risks: `dm_bm_write_lock_zero()` assumes the caller will fully initialize the block to avoid data leakage. Comments mention historical or adjacent APIs not present here (`dm_bm_unlock_move`, `flush_and_unlock`), so consumers should follow this header, not external recollection.
- Study notes: validator `check()` runs on first read of a block into cache; `prepare_for_write()` runs before writeback.

## `sources/bpf-next/drivers/md/persistent-data/dm-btree-internal.h`
- Purpose: internal layout and helper declarations for persistent btree implementation.
- Important symbols/configuration: `struct node_header`, `struct btree_node`, node flag bits, rolling spine structs (`ro_spine`, `shadow_spine`), accessor helpers (`key_ptr`, `value_ptr`, `value64`), `lower_bound()`, and `btree_get_overwrite_leaf()`.
- Dependencies: uses `dm-btree.h` types plus transaction-manager/block-manager internals.
- Integration role: shared private substrate for `dm-btree.c`, `dm-btree-spine.c`, and `dm-btree-remove.c`.
- Risks: on-disk structure packing/alignment is ABI-relevant; `node_header` must stay 8-byte aligned for 64-bit keys. `value_ptr()` arithmetic assumes validated metadata.
- Study notes: the “rolling locks” idea is central: at most two nodes are kept locked while traversing/shadowing, which shapes the insertion/removal algorithms.

## `sources/bpf-next/drivers/md/persistent-data/dm-btree-remove.c`
- Purpose: removal/rebalancing algorithms for immutable B+ trees under the rolling-lock/shadowing constraints.
- Important symbols/configuration: sibling rebalance helpers (`rebalance2`, `rebalance3`), merge/delete helpers, `remove_raw()`, `dm_btree_remove()`, and `dm_btree_remove_leaves()`.
- Dependencies: depends heavily on spine helpers, `dm_tm_shadow_block()`, child refcount management (`inc_children`), and btree node layout helpers.
- Integration role: provides mutation counterpart to insertion/lookup while preserving copy-on-write and minimum occupancy constraints.
- Risks: logic is complex and correctness-sensitive. Parent pointers are manually patched after shadowing children. Functions assume tree invariants established by validators and insertion code; corruption can lead to `-EILSEQ`/`-EINVAL`.
- Study notes: read the top comment first; it explains the deletion strategy better than the code. `remove_leaves()` repeatedly removes contiguous bottom-level keys without pruning empty upper subtrees.

## `sources/bpf-next/drivers/md/persistent-data/dm-btree-spine.c`
- Purpose: validator and rolling-spine primitives for read-only and shadowing traversal of btree nodes.
- Important symbols/configuration: `btree_node_validator`, `bn_read_lock()`, `new_block()`, `unlock_block()`, `init_ro_spine()/ro_step()`, `init_shadow_spine()/shadow_step()`, and `init_le64_type()`.
- Dependencies: transaction manager for shadowing and block locks; checksum helper from block manager.
- Integration role: isolates the mechanics of traversing/shadowing at most two nodes at a time, which higher-level insert/remove code builds on.
- Risks: `shadow_parent()` assumes exactly two locked nodes; misuse is a bug. `node_check()` validates format but only basic invariants, not semantic ordering of keys.
- Study notes: `init_le64_type()` is the utility value type for internal-node child block references, using run-based inc/dec over contiguous block ranges.

## `sources/bpf-next/drivers/md/persistent-data/dm-btree.c`
- Purpose: main persistent B+ tree implementation for lookup, insertion/overwrite, deletion of entire trees, key finding, walking, and cursor iteration.
- Important symbols/configuration: on-disk value annotations (`__dm_bless_for_disk` flow), `dm_btree_empty/del/lookup/lookup_next/insert/insert_notify/find_* /walk/cursor_*`, and node split/rebalance helpers.
- Dependencies: block manager, transaction manager, space map, spine internals, and value-type callbacks for leaf semantics.
- Integration role: core indexed metadata structure reused by arrays, space maps, and overflow refcount trees.
- Risks: only single-level trees support `walk()` and overwrite-leaf optimization. Insert path has many copy-on-write corner cases: root split beneath, sibling rebalance, and overwrite vs true insert. `dm_btree_del()` uses an explicit heap stack with depth limit `MAX_SPINE_DEPTH`.
- Study notes: distinguish “levels” in `dm_btree_info` from tree depth; multi-level here means nested trees, not just internal-node height. `dm_btree_lookup_next()` is the sparse-scan helper used to find the next existing leaf key.

## `sources/bpf-next/drivers/md/persistent-data/dm-btree.h`
- Purpose: public btree API and data/value semantics for persistent DM metadata.
- Important symbols/configuration: disk-format annotations macros, `struct dm_btree_value_type`, `struct dm_btree_info`, CRUD APIs, range remove, key-finding APIs, and `struct dm_btree_cursor`.
- Dependencies: built directly on `dm-block-manager.h`; callers also need a transaction manager instance.
- Integration role: generic reusable persistent B+ tree abstraction for arbitrary leaf value sizes, with explicit reference-count hooks for copy-on-write duplication/deletion.
- Risks: comments call out limitations: `walk()` and cursors are for single-level trees only. Callers must correctly manage little-endian on-disk values when inserting/overwriting.
- Study notes: `inc` is for duplicated existing values, not new insertions. That distinction matters for refcounted values stored in leaves.

## `sources/bpf-next/drivers/md/persistent-data/dm-persistent-data-internal.h`
- Purpose: tiny private utility header.
- Important symbols/configuration: `dm_hash_block()` hashes `dm_block_t` into a masked bucket using a large prime.
- Dependencies: depends only on `dm-block-manager.h`.
- Integration role: shared hashing helper for the transaction-manager shadow table and space-map IE cache.
- Risks: hash truncates `dm_block_t` to `unsigned int` before multiplication, so it is a distribution helper, not a full-width cryptographic or collision-resistant hash.
- Study notes: bucket count is caller-defined through `hash_mask`; this helper assumes power-of-two masking.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-common.c`
- Purpose: shared low-level space-map engine managing per-block reference counts using bitmap blocks plus an overflow btree for counts greater than 2.
- Important symbols/configuration: index/bitmap validators, `struct ll_disk` initialization/open/create paths, bitmap encoding helpers (`sm_lookup_bitmap`, `sm_set_bitmap`), free-block search, `sm_ll_insert/inc/dec/commit`, and metadata-vs-disk index backends.
- Dependencies: transaction manager for block shadowing/allocation, btree for bitmap index and overflow refcounts, checksum validators, and `dm_hash_block()` for cache indexing.
- Integration role: this is the real allocator/accounting core beneath both metadata and regular disk space-map frontends.
- Risks: encoding is dense and subtle: 2 bits per block encode `0`, `1`, `2`, or “many”, with exact counts >2 stored separately. Increment/decrement paths temporarily drop bitmap locks when touching overflow leaves, so context management (`inc_context`) is critical. Metadata variant is size-limited by a fixed inline index; disk variant uses a btree-backed cacheable index.
- Study notes: `none_free_before` is a search hint to accelerate free-space scans inside bitmap blocks. `sm_ll_find_common_free_block()` is rollback-safe allocation logic: a block must be free in both old and current transactions.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-common.h`
- Purpose: private format/API definitions for the low-level space-map engine.
- Important symbols/configuration: `struct disk_index_entry`, `struct disk_metadata_index`, `struct ll_disk`, `struct disk_sm_root`, bitmap header format, cache sizing (`IE_CACHE_SIZE`), and ll API prototypes.
- Dependencies: built on `dm-btree.h`.
- Integration role: defines the on-disk ABI used by `dm-space-map-common.c` and the root blob copied into higher-level superblocks.
- Risks: structure packing/alignment is persistent-format sensitive. `MAX_METADATA_BITMAPS` hard-limits the inline metadata index backend.
- Study notes: the comment succinctly describes the format split: bitmap tree for 0/1/2/many state, overflow refcount tree for exact “many”.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-disk.c`
- Purpose: `dm_space_map` implementation for general disk metadata, backed by `ll_disk` and transaction-safe old/current views.
- Important symbols/configuration: `struct sm_disk`, ops table methods (`extend`, `get_nr_free`, `set_count`, `inc_blocks`, `new_block`, `commit`, `copy_root`), and constructors `dm_sm_disk_create/open`.
- Dependencies: low-level ll space-map functions from `dm-space-map-common.c`, transaction manager, and exported `dm_space_map` interface.
- Integration role: wraps low-level bitmap/refcount machinery behind the generic `dm_space_map` vtable used by higher layers.
- Risks: free-space accounting is intentionally conservative: `get_nr_free()` subtracts allocations made in the current transaction because rollback safety forbids reusing blocks from the previous committed view. `new_block()` scans in two ranges to avoid starvation around `begin`.
- Study notes: `old_ll` snapshots the committed state; `ll` is current transactional state. `sm_disk_commit()` copies `ll` into `old_ll` after flushing changes.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-disk.h`
- Purpose: public constructor declarations for the disk-backed space-map variant.
- Important symbols/configuration: `dm_sm_disk_create()` and `dm_sm_disk_open()`.
- Dependencies: opaque `dm_space_map`, `dm_transaction_manager`, and `dm_block_t`.
- Integration role: exposes the non-self-hosted space-map implementation used when a transaction manager manages some other structure’s allocation state.
- Risks: header notes two-phase construction due to the cyclic dependency between transaction manager and space map.
- Study notes: unlike metadata space maps, this variant is created/opened directly rather than via an `init` plus separate create/open sequence.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-metadata.c`
- Purpose: self-hosting metadata space-map implementation that can allocate blocks for the metadata structures that describe itself, including recursive allocation handling and threshold callbacks.
- Important symbols/configuration: `struct sm_metadata`, threshold logic, `struct bop_ring_buffer`, recursive op tracking (`recursion_count`, `uncommitted`), bootstrap ops vs normal ops, `sm_metadata_extend()`, `dm_sm_metadata_init/create/open()`.
- Dependencies: low-level ll space-map engine, transaction manager, and generic `dm_space_map` interface.
- Integration role: solves the cycle “space map metadata needs allocations managed by itself” by buffering recursive inc/dec operations and by temporarily switching to bootstrap allocation mode during initialization/extension.
- Risks: recursion handling is the core hazard. `MAX_RECURSIVE_ALLOCATIONS` bounds deferred operations; overflow becomes `-ENOMEM`. The object mutates its own ops table between bootstrap and normal behavior, so call sequencing matters. `count_is_more_than_one()` intentionally over-approximates when overflow refcounts are present.
- Study notes: `in()/out()` define the recursion protocol. `apply_bops()` commits deferred block operations only when unwinding the outermost recursion. Threshold callbacks are edge-triggered on free-space crossing, not level-triggered.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map-metadata.h`
- Purpose: API and limits for the metadata space-map variant.
- Important symbols/configuration: `DM_SM_METADATA_BLOCK_SIZE`, `DM_SM_METADATA_MAX_BLOCKS`, `DM_SM_METADATA_MAX_SECTORS`, and constructors `dm_sm_metadata_init/create/open`.
- Dependencies: transaction manager and `dm_block_t`.
- Integration role: defines the self-managed metadata allocator’s public lifecycle.
- Risks: metadata device size is explicitly capped by the fixed inline index design; callers must honor these limits or creation clamps them.
- Study notes: the max-block formula matches the inline-index layout described in `dm-space-map-common.h`.

## `sources/bpf-next/drivers/md/persistent-data/dm-space-map.h`
- Purpose: abstract vtable interface for persistent per-block reference-count maps.
- Important symbols/configuration: `struct dm_space_map`, threshold callback type, and inline wrappers `dm_sm_*`.
- Dependencies: uses `dm_block_t` from the block-manager layer.
- Integration role: common allocator/accounting API consumed by the transaction manager and implemented by disk and metadata space-map backends.
- Risks: semantics are stricter than a simple free-count map. `get_nr_free()` means “allocatable now without violating rollback safety”, not merely zero-refcount blocks.
- Study notes: `new_block()` both finds and increments a block. The root-copy APIs expose a small serialized summary blob to be stored in a higher-level superblock.

## `sources/bpf-next/drivers/md/persistent-data/dm-transaction-manager.c`
- Purpose: transaction scope manager tying together block manager and space map, enforcing copy-on-write immutability, reference counting, commit phases, shadow tracking, and non-blocking read clones.
- Important symbols/configuration: `struct dm_transaction_manager`, shadow table (`shadow_info`, RB buckets), prefetch set for clones, `dm_tm_pre_commit/commit/new_block/shadow_block/read_lock/inc/dec/ref`, `dm_tm_with_runs()`, and `dm_tm_create_with_sm/open_with_sm`.
- Dependencies: depends on block manager, both space-map implementations, hashing helper, and kernel RB tree/mutex/spinlock infrastructure.
- Integration role: this is the coordination layer every higher-level persistent structure uses. It owns allocation, block shadowing, and commit ordering.
- Risks: clone managers are read-mostly and many APIs intentionally return `-EWOULDBLOCK`; consumers must handle that path. Shadow tracking can silently miss inserts on allocation failure, which is acceptable but may cause redundant shadows. `dm_tm_commit()` assumes the caller has already prepared and locked the superblock for phase 2.
- Study notes: `dm_tm_pre_commit()` flushes everything except the caller-managed superblock. `dm_tm_shadow_block()` optimizes repeated mutation of already-shadowed blocks and tells callers whether child refcounts must be incremented because the block was shared.

## `sources/bpf-next/drivers/md/persistent-data/dm-transaction-manager.h`
- Purpose: public transaction-manager API and usage model.
- Important symbols/configuration: lifecycle APIs, 2-phase commit contract, writeable block acquisition (`new_block`, `shadow_block`), read lock, direct refcount adjustments, non-blocking clone support, run-coalescing helper, and constructors that create/open a transaction manager with a self-managed metadata space map.
- Dependencies: built on `dm-block-manager.h`; interacts with abstract `dm_space_map`.
- Integration role: this is the main entry point for persistent metadata clients; it centralizes all mutating access so upper layers never manipulate block-manager writes directly.
- Risks: comments explicitly forbid certain clone operations and warn that callers must not touch the original block after shadowing. Correctness depends on callers respecting the 2-phase commit discipline around superblock updates.
- Study notes: this header is the best high-level map of the subsystem: block manager for IO/locking, space map for allocation/refcounts, transaction manager for immutability and commit orchestration.
