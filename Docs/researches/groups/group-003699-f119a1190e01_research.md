## `sources/bpf-next/fs/xfs/scrub/xfile.c`
- Purpose: implements `xfile`, a tmpfs/shmem-backed temporary storage object for online scrub/repair code that needs large, pageable, indexed memory without exposing it to userspace.
- Important symbols: `xfile_create`/`xfile_destroy` manage an unlinked shmem file; `xfile_load`/`xfile_store` do page-cache-based memcpy I/O and normalize short/error cases to `-ENOMEM`; `xfile_get_folio`/`xfile_put_folio` expose locked folios for in-place access; `xfile_seek_data` and `xfile_discard` support sparse scanning and cache truncation.
- Configuration/details: uses `shmem_kernel_file_setup`, `VMA_NORESERVE`, `mapping_set_gfp_mask(..., GFP_KERNEL)` to avoid highmem backing, and a private `lock_class_key` so lockdep treats xfiles separately from normal inodes.
- Dependencies: Linux shmem/folio/pagecache APIs, `memalloc_nofs_save`, XFS tracepoints, and callers that provide their own concurrency control.
- Integration role: scratch storage layer for scrub helpers like `xfarray`; effectively a swappable staging buffer that behaves like memory but is backed by tmpfs page cache.
- Risks: no internal locking; partial progress is collapsed to `-ENOMEM`, which is convenient for callers but loses precise fault cause; `xfile_get_folio` assumes requested ranges do not span a folio; dirtying folios to pin them in cache is subtle and easy to misuse.
- Study notes: the key design choice is “treat a shmem file like pageable RAM”; read the size-extension path before `SGP_CACHE` allocations and the writeback-error checks to understand failure handling.

## `sources/bpf-next/fs/xfs/scrub/xfile.h`
- Purpose: public interface for scrub temporary files.
- Important symbols: `struct xfile { struct file *file; }`, `XFILE_ALLOC`, `XFILE_MAX_FOLIO_SIZE`, and helpers `xfile_bytes`, `xfile_get_folio`, `xfile_discard`, `xfile_seek_data`.
- Dependencies: VFS inode/file APIs and folio definitions.
- Integration role: minimal wrapper API used by scrub code to hide shmem details.
- Risks: interface exposes raw folios and assumes callers obey locking/lifetime rules from the `.c` file.
- Study notes: `xfile_bytes` reports allocated backing via `i_blocks << SECTOR_SHIFT`, not logical file length.

## `sources/bpf-next/fs/xfs/scrub/xfs_scrub.h`
- Purpose: compile-time gate for XFS online scrub ioctls.
- Important symbols: `xfs_ioc_scrub_metadata`, `xfs_ioc_scrubv_metadata`; when `CONFIG_XFS_ONLINE_SCRUB` is off they become `-ENOTTY` stubs.
- Dependencies: Kconfig symbol `CONFIG_XFS_ONLINE_SCRUB`.
- Integration role: keeps ioctl call sites buildable regardless of scrub support.
- Risks: callers must treat `-ENOTTY` as feature absence, not operational failure.
- Study notes: this header is purely configuration glue; no scrub mechanics are here.

## `sources/bpf-next/fs/xfs/xfs_acl.c`
- Purpose: POSIX ACL serialization, xattr-backed storage, retrieval, update, and cache invalidation for XFS.
- Important symbols: `xfs_acl_from_disk` and `xfs_acl_to_disk` translate between on-disk `xfs_acl` and in-core `posix_acl`; `xfs_get_acl` fetches root attrs `SGI_ACL_FILE`/`SGI_ACL_DEFAULT`; `__xfs_set_acl` updates/removes attrs; `xfs_set_acl` handles mode synchronization; `xfs_forget_acl` invalidates cached ACLs on raw xattr changes.
- Dependencies: xattr/attr ops (`xfs_attr_get`, `xfs_attr_change`), Linux POSIX ACL helpers, inode cache helpers, XFS transaction APIs for mode updates.
- Integration role: bridges generic VFS ACL hooks to XFS root attribute storage.
- Risks: on-disk ACL validation is strict and corruption returns `-EFSCORRUPTED`; default ACLs are rejected for nondirectories; ACL xattr update and mode update are intentionally split, so mode changes happen only after successful attr mutation.
- Study notes: `xfs_set_acl`’s ordering is the important correctness detail; it avoids changing mode if xattr update fails with `ENOSPC`.

## `sources/bpf-next/fs/xfs/xfs_acl.h`
- Purpose: ACL feature declarations and no-op fallbacks when POSIX ACL support is disabled.
- Important symbols: `xfs_get_acl`, `xfs_set_acl`, `__xfs_set_acl`, `xfs_forget_acl`; under `!CONFIG_XFS_POSIX_ACL`, exported operations become `NULL` or trivial inline stubs.
- Dependencies: `CONFIG_XFS_POSIX_ACL`.
- Integration role: allows VFS operation tables to compile conditionally without pervasive `#ifdef`s.
- Risks: the `NULL` macro definitions mean call sites must be prepared to install null function pointers, not invoke them blindly.
- Study notes: the split between `xfs_set_acl` and `__xfs_set_acl` mirrors VFS-facing logic vs raw attr mutation.

## `sources/bpf-next/fs/xfs/xfs_aops.c`
- Purpose: XFS address-space operations, including buffered writeback, DAX writeback, iomap-based reads, ioend completion, zoned-device write handling, swap activation, and append size updates.
- Important symbols: `xfs_setfilesize`; `xfs_end_io`/`xfs_end_bio`/`xfs_end_ioend_write`; cached mapping validation via `xfs_imap_valid`; block mapping/allocation via `xfs_map_blocks`; zoned variants `xfs_zoned_*`; operation tables `xfs_address_space_operations` and `xfs_dax_aops`.
- Dependencies: iomap, dax, reflink/COW helpers, unwritten extent conversion, zone allocation APIs, inodegc flush, bio integrity helpers.
- Integration role: central VM/VFS glue for XFS file data I/O paths.
- Risks: correctness depends on fork sequence numbers (`if_seq`) to invalidate stale mappings; writeback error paths must punch stale delalloc/COW state; async completion paths split between immediate completion and workqueue completion depending on transaction needs; zoned and reflink cases have separate semantics.
- Study notes: read `xfs_map_blocks` carefully: it is the core buffered-write mapping state machine, handling COW precedence, delalloc conversion, hole detection, and retry on COW races.

## `sources/bpf-next/fs/xfs/xfs_aops.h`
- Purpose: declarations for XFS address-space ops and a few shared helpers.
- Important symbols: `xfs_address_space_operations`, `xfs_dax_aops`, `xfs_setfilesize`, `xfs_end_bio`.
- Dependencies: XFS inode/bio types, VFS `address_space_operations`.
- Integration role: shared header for VM/I/O code paths.
- Risks: minimal; mostly linkage surface.
- Study notes: this header is small because most writeback policy stays internal to `xfs_aops.c`.

## `sources/bpf-next/fs/xfs/xfs_attr_inactive.c`
- Purpose: tears down an inode’s attribute fork during inactivation by invalidating remote-value buffers, recursively dismantling attr trees, truncating extents, and removing in-core/on-disk attr fork state.
- Important symbols: `xfs_attr3_rmt_stale`, `xfs_attr3_leaf_inactive`, `xfs_attr3_node_inactive`, `xfs_attr3_root_inactive`, `xfs_attr_inactive`.
- Dependencies: attr btree/leaf helpers, remote-attr buffer invalidation, transactions, extent truncation, sickness marking (`xfs_dirattr_mark_sick`).
- Integration role: cleanup path for inode reclaim/unlink when xattrs exist.
- Risks: recursive tree walk is depth-checked against `XFS_DA_NODE_MAXDEPTH`; many corruption exits mark the attr fork sick; transaction rolling mid-teardown is required for large trees; in-core fork is zapped even on error, so failure handling is asymmetric between incore and ondisk state.
- Study notes: the “reinitialize root/leaf before truncating extents” step is the crash-consistency detail to remember.

## `sources/bpf-next/fs/xfs/xfs_attr_item.c`
- Purpose: logged deferred extended-attribute intent/done machinery (`ATTRI`/`ATTRD`), including shared name/value storage, formatting for the log, deferred execution, recovery, and relogging.
- Important symbols: `xfs_attri_log_nameval_{alloc,get,put}` manage shared payloads; `xfs_attr_create_intent`, `xfs_attr_create_done`, `xfs_attr_finish_item`, `xfs_attr_recover_work`, `xfs_attr_relog_intent`; log recovery handlers `xlog_recover_attri_commit_pass2` and `xlog_recover_attrd_commit_pass2`; `xfs_attr_defer_add` adds deferred attr work.
- Dependencies: XFS defer framework, log item ops, attr state machines (`xfs_attr_set_iter`, `xfs_attr_init_*_state`), recovery iget helpers, parent-pointer feature checks, namespace/name/value validators.
- Integration role: makes xattr updates crash-replayable and resumable across transaction rolls.
- Risks: heavy validation burden because replay reconstructs work from log payloads; reference-counted payload sharing between intent items and deferred state is subtle; operation-specific field interpretation (`name_len` vs `old/new_name_len`) must stay consistent across format, replay, and validation.
- Study notes: the core abstraction is “deferred attr op + shared payload + redo log item”; parent-pointer ops are special cases throughout and worth tracking separately.

## `sources/bpf-next/fs/xfs/xfs_attr_item.h`
- Purpose: type declarations for logged attr intents/dones and shared name/value payloads.
- Important symbols: `struct xfs_attri_log_nameval`, `struct xfs_attri_log_item`, `struct xfs_attrd_log_item`, `enum xfs_attr_defer_op`, `xfs_attr_defer_add`.
- Dependencies: XFS log-item infrastructure and `kvec`.
- Integration role: defines the kernel-side in-memory shape backing the attr defer/recovery code.
- Risks: comments note dual ownership/lifetime of name/value buffers between normal execution and recovery paths.
- Study notes: `new_name`/`new_value` are only meaningful for parent-pointer replace operations.

## `sources/bpf-next/fs/xfs/xfs_attr_list.c`
- Purpose: enumerates inode attributes from shortform, single-leaf, or node/leaf btree storage into a caller-provided list/search callback, preserving hash-order cursor semantics.
- Important symbols: `xfs_attr_shortform_list`, `xfs_attr_node_list_lookup`, `xfs_attr_node_list`, `xfs_attr3_leaf_list_int`, `xfs_attr_leaf_list`, `xfs_attr_list_ilocked`, `xfs_attr_list`.
- Dependencies: attr shortform/leaf/node parsers, cursor struct `xfs_attrlist_cursor_kern`, transaction buffer reads, namespace/name validation, fork sickness reporting.
- Integration role: backend for `listxattr`-style operations and internal attr scans.
- Risks: cursor resynchronization is delicate; shortform listing has a sort fallback when buffer space is insufficient; corruption checks are pervasive and can mark attr fork sick; incomplete attrs are optionally skipped.
- Study notes: the shortform path is unusual because on-disk order is not hash order, so it synthesizes sortable records when pagination is needed.

## `sources/bpf-next/fs/xfs/xfs_bio_io.c`
- Purpose: simple block-device read/write helper for raw metadata I/O buffers, with explicit support for vmalloc-backed buffers.
- Important symbols: `xfs_rw_bdev`; helper `bio_max_vecs`.
- Dependencies: block layer bio APIs, `bdev_rw_virt`, vmalloc detection and cache invalidation.
- Integration role: low-level utility for direct block-device transfers outside the normal XFS buffer-cache path.
- Risks: vmalloc path chains bios until the whole range is covered; read path must invalidate vmap cache; metadata/sync flags are always forced.
- Study notes: the fast path bypasses bio construction entirely for non-vmalloc buffers.

## `sources/bpf-next/fs/xfs/xfs_bmap_item.c`
- Purpose: deferred bmap update logging (`BUI`/`BUD`) for redoable extent map/unmap operations, plus recovery and relogging.
- Important symbols: `xfs_bui_init`, `xfs_bui_release`, `xfs_bmap_update_log_item`, `xfs_bmap_update_create_intent`, `xfs_bmap_update_finish_item`, `xfs_bmap_recover_work`, `xfs_bmap_relog_intent`; recovery handlers `xlog_recover_bui_commit_pass2` and `xlog_recover_bud_commit_pass2`.
- Dependencies: XFS defer framework, extent-map validators, group intent refs (`xfs_group_intent_get/put`), inode iget for replay, `xfs_bmap_finish_one`.
- Integration role: crash-safe redo log layer for metadata extent updates, especially where work spans rolled transactions.
- Risks: code assumes exactly `XFS_BUI_MAX_FAST_EXTENTS == 1`; delayed-block accounting is pre-adjusted and must be undone on cancel; replay validates owner, extent ranges, flags, and realtime-vs-data-fork consistency.
- Study notes: despite the general-looking format, this implementation is intentionally single-extent-per-intent in the fast path.

## `sources/bpf-next/fs/xfs/xfs_bmap_item.h`
- Purpose: declarations and structure layouts for BUI/BUD log items and helpers.
- Important symbols: `XFS_BUI_MAX_FAST_EXTENTS`, `struct xfs_bui_log_item`, `struct xfs_bud_log_item`, `xfs_bui_log_space`, `xfs_bud_log_space`, `xfs_bmap_defer_add`.
- Dependencies: XFS log-format structures and deferred bmap intent type.
- Integration role: shared ABI between bmap defer code and log/recovery code.
- Risks: `XFS_BUI_MAX_FAST_EXTENTS` being fixed at 1 is a key assumption that many validations depend on.
- Study notes: comments frame BUI/BUD as analogous to other XFS intent/done pairs such as EFI/EFD.

## `sources/bpf-next/fs/xfs/xfs_bmap_util.c`
- Purpose: mixed bag of extent/block utility routines: fsblock-to-daddr conversion, zeroing, extent counting, `getbmap`, delayed-allocation punching, EOF block cleanup, preallocate/punch/collapse/insert file-space operations, and extent swapping/defrag support.
- Important symbols: `xfs_fsb_to_db`, `xfs_zero_extent`, `xfs_bmap_count_blocks`, `xfs_getbmap`, `xfs_bmap_punch_delalloc_range`, `xfs_can_free_eofblocks`, `xfs_free_eofblocks`, `xfs_alloc_file_space`, `xfs_free_file_space`, `xfs_collapse_file_space`, `xfs_insert_file_space`, `xfs_swap_extents`.
- Dependencies: bmap and iext APIs, transactions, quota attachment, reflink/COW cancellation, page-cache flush/invalidate, realtime/zoned allocation helpers, defer framework, rmap-enabled swap path.
- Integration role: core inode extent-manipulation support used by fallocate/punch-hole/collapse-range/insert-range/ioctl defrag paths and internal cleanup.
- Risks: many paths assume exact locking (`IOLOCK_EXCL`, `MMAPLOCK_EXCL`, `ILOCK_EXCL`) and stable DIO state; `getbmap` semantics vary by fork and flags; swapext has many format/reflink/quota/timestamp invariants; rmap-based swapping is transactionally complex and can roll many times.
- Study notes: there are two very different swap strategies: whole-fork swap without rmap, and extent-by-extent remap with rmap. The latter is much more stateful.

## `sources/bpf-next/fs/xfs/xfs_bmap_util.h`
- Purpose: declarations for bmap utility helpers and related types.
- Important symbols: `xfs_bmap_punch_delalloc_range`, `struct kgetbmap`, `xfs_getbmap`, file-space manipulation APIs, EOF block helpers, `xfs_swap_extents`, `xfs_flush_unmap_range`, realtime allocation stub `xfs_bmap_rtalloc`.
- Dependencies: `CONFIG_XFS_RT` controls the realtime allocator stub behavior.
- Integration role: public internal header for extent-manipulation services used across XFS.
- Risks: when realtime support is off, attempted RT allocation is treated as corruption via `-EFSCORRUPTED`.
- Study notes: the header cleanly separates generic API from internals still provided by `xfs_bmap.c`.

## `sources/bpf-next/fs/xfs/xfs_buf.c`
- Purpose: XFS metadata buffer cache and I/O engine: allocation, lookup, hashing, LRU/shrinker integration, locking, read/write submission, delayed write lists, error handling/retries, buftarg lifecycle, and corruption/staleness handling.
- Important symbols: buffer lifecycle (`xfs_buf_alloc`, `xfs_buf_free`, `xfs_buf_destroy`), cache lookup/insert (`xfs_buf_get_map`, `xfs_buf_lookup`, `xfs_buf_find_insert`), read paths (`xfs_buf_read_map`, `xfs_buf_read_uncached`, readahead), locking (`xfs_buf_lock`, `xfs_buf_trylock`, `xfs_buf_unlock`), submission/completion (`xfs_buf_submit`, `xfs_buf_bio_end_io`, `__xfs_buf_ioend`), delayed write helpers, buftarg init/drain/shrinker routines.
- Dependencies: Linux rhashtable, list_lru, shrinker, bio/block APIs, DAX/device helpers, XFS log and buf-item integration, tmpfs memory-backed buftarg support (`xmbuf_map_backing_mem`).
- Integration role: foundational metadata cache for nearly all on-disk XFS structures and log-driven writeback.
- Risks: state machine is subtle: stale buffers remain hash-visible until reclaimed but are treated specially; async write retry/permanent failure logic can escalate to filesystem shutdown; locking order and LRU/refcount interactions are explicitly constrained; verification hooks are optional in a few paths and revalidation is needed for cached buffers lacking `b_ops`.
- Study notes: the most important concepts are “cached vs uncached buffer”, “stale buffer semantics”, and “async write error escalation”. The comments on lock ordering and shutdown behavior are essential context.

## `sources/bpf-next/fs/xfs/xfs_buf.h`
- Purpose: type/flag definitions and public internal API for XFS buffers and buffer targets.
- Important symbols: buffer flags (`XBF_*`, `_XBF_*`), `struct xfs_buftarg`, `struct xfs_buf_map`, `struct xfs_buf_ops`, `struct xfs_buf`, inline helpers like `xfs_buf_incore`, `xfs_buf_get`, `xfs_buf_read`, `xfs_buf_relse`, `xfs_buf_oneshot`, `xfs_buf_ispinned`, checksum helpers, buftarg APIs.
- Dependencies: Linux block, DAX, list-lru, lockref, semaphore, waitqueue, `kvec`/memory helpers.
- Integration role: central contract for all metadata buffer users, verifiers, delayed-write lists, and buftarg owners.
- Risks: API users must honor ownership rules around locks and references, especially after async submit; some flags are internal-only vs call-argument-only, and misuse would corrupt state assumptions.
- Study notes: the structure layout comments matter: first cacheline is optimized for cache-hit lookup/lock paths; `b_rhash_key == XFS_BUF_DADDR_NULL` is the uncached-buffer discriminator throughout the implementation.
