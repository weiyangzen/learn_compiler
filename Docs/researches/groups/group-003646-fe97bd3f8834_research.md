## `sources/bpf-next/fs/ocfs2/quota_global.c`
- Purpose: Implements OCFS2’s cluster-aware global quota file path: on-disk/global dquot serialization, raw quota-file I/O, quota info read/write, dquot acquire/release, periodic sync, and integration with VFS quota ops.
- Important symbols: `ocfs2_global_disk2memdqb()` / `ocfs2_global_mem2diskdqb()` translate between `struct ocfs2_global_disk_dqblk` and `struct dquot`; `ocfs2_quota_read()` / `ocfs2_quota_write()` bypass pagecache and operate via extent mapping plus physical block I/O; `ocfs2_lock_global_qf()` / `ocfs2_unlock_global_qf()` combine inode cluster lock, `i_rwsem`, and `ip_alloc_sem`; `__ocfs2_sync_dquot()` merges local delta state into the global tree and updates grace timers; `qsync_work_fn()` periodically scans active dquots; `ocfs2_quota_operations` exports the filesystem’s dquot hooks.
- Dependencies/configuration: Relies on quota core (`dquot`, `dqio_sem`, `qtree_*`, `sb_dqinfo()`), OCFS2 journaling (`ocfs2_start_trans`, `ocfs2_journal_access_dq`, `ocfs2_commit_trans`), cluster/inode locks, extent mapping, ECC validation, delayed work, and local quota helpers from `quota_local.c`.
- Integration role: This is the authoritative shared-quota side for clustered quota accounting. Local quota files accumulate node-local deltas, and this file serializes convergence into the global quota tree plus global metadata block.
- Risks: Lock ordering is intentionally complex and deadlock-sensitive; several paths require “transaction not already started” or “caller holds cluster lock” invariants; short reads/writes are escalated to `-EIO`; `ocfs2_mark_dquot_dirty()` has a deliberate hack to avoid grabbing the global lock when a transaction already exists; release/acquire paths must keep global `dq_use_count` and local file lifetime in sync.
- Study notes: Read the top-of-file locking comment first; then trace `ocfs2_acquire_dquot()`, `__ocfs2_sync_dquot()`, and `ocfs2_release_dquot()` as the core lifecycle; periodic sync via `dquot_scan_active()` explains how local and global state eventually reconcile.

## `sources/bpf-next/fs/ocfs2/quota_local.c`
- Purpose: Manages per-node local quota files: on-disk layout math, chunk bitmap loading, local dquot allocation/free, quota recovery after node failure, and quota format registration.
- Important symbols: `ol_*` helpers compute chunk/block/offset layout inside local quota files; `ocfs2_modify_bh()` is the generic “start transaction, modify quota block, dirty” helper; `ocfs2_local_check_quota_file()` validates local/global quota headers; `ocfs2_begin_quota_recovery()` / `ocfs2_finish_quota_recovery()` collect and replay orphaned local quota usage into the global file; `ocfs2_local_read_info()` loads both global info and local chunk state, marks the local file dirty/in-use; `ocfs2_create_local_dquot()` allocates a slot in the chunk bitmap; `ocfs2_local_release_dquot()` frees it.
- Dependencies/configuration: Depends on `quota_global.c` for global quota metadata and release/sync operations, on OCFS2 inode/extent/journal helpers, and on local cache slabs like `ocfs2_qf_chunk_cachep`. `ocfs2_quota_format` registers `QFMT_OCFS2` with the quota core.
- Integration role: This is the fast node-local delta layer. Each node writes its own local modifications cheaply, then global sync/recovery consumes those deltas and maintains cluster-wide correctness.
- Risks: File layout calculations must stay exact; recovery walks raw bitmaps and disk entries and assumes journal replay already stabilized the file; chunk growth updates both file size and metadata, so partial failure handling matters; `ocfs2_local_free_info()` only marks the file clean if every entry is free and no recovery remains pending.
- Study notes: Follow `ocfs2_local_read_info()` to understand mount-time initialization, then `ocfs2_create_local_dquot()` / `ocfs2_local_write_dquot()` for steady-state writes, and finally `ocfs2_recover_local_quota_file()` for crash recovery semantics.

## `sources/bpf-next/fs/ocfs2/refcounttree.c`
- Purpose: Implements OCFS2 refcount trees, copy-on-write, shared extent reference accounting, and reflink/remap support for regular data and xattr value extents.
- Important symbols: `struct ocfs2_cow_context` carries the state for CoW/refcount edits; `ocfs2_lock_refcount_tree()` / `ocfs2_unlock_refcount_tree()` manage cached tree objects plus cluster locking and generation validation; `ocfs2_create_refcount_tree()`, `ocfs2_set_refcount_tree()`, and `ocfs2_remove_refcount_tree()` manage inode attachment to a tree; `ocfs2_get_refcount_rec()`, `ocfs2_insert_refcount_rec()`, `ocfs2_split_refcount_rec()`, `__ocfs2_increase_refcount()`, and `__ocfs2_decrease_refcount()` are the core refcount-record mutation engine; `ocfs2_refcount_cow()` / `ocfs2_refcount_cow_xattr()` drive CoW; `ocfs2_reflink_ioctl()` and remap helpers build higher-level file sharing.
- Dependencies/configuration: Deeply coupled to OCFS2 extent trees, metadata caching, allocator reservation, journaling credits, dealloc contexts, xattr code, inode locking, pagecache/JBD copying paths, quota charging on reflinked extents, and cluster DLM-backed refcount locks.
- Integration role: This is OCFS2’s shared-data substrate. It lets multiple inodes or xattr extents point at the same physical clusters, then safely breaks sharing on write through transactional CoW and refcount tree updates.
- Risks: Many invariants depend on exact journal credit estimation and tree expansion logic; tree generation changes can invalidate cached lock objects and trigger retry; record splitting/sorting mixes 64-bit cpos ordering with 32-bit btree keys and is subtle; CoW paths must coordinate pagecache, writeback mode, extent map invalidation, and delayed deallocation without leaking or double-freeing clusters.
- Study notes: Read in layers: tree object caching/locking first, then record lookup/split/merge routines, then `ocfs2_make_clusters_writable()` as the main CoW transaction, and finally reflink entrypoints (`ocfs2_reflink*`) for user-visible sharing behavior.

## `sources/bpf-next/fs/ocfs2/refcounttree.h`
- Purpose: Declares the refcount tree object and exports the public APIs for refcount mutation, CoW, reflink, and related helpers.
- Important symbols: `struct ocfs2_refcount_tree` combines rb-tree membership, generation tracking, kref lifetime, rwsem/DLM lock state, and metadata-cache hooks; `struct ocfs2_post_refcount` is an extension point for extra work that must run in the same transaction as refcount updates.
- Dependencies/configuration: Pulls together inode, buffer-head, allocation-context, dealloc-context, xattr, and journaling-facing interfaces without defining their internals here.
- Integration role: Header contract between refcount/reflink code and the rest of OCFS2, especially xattr code, extent modification paths, and ioctl/remap call sites.
- Risks: API callers must satisfy lock/transaction preconditions documented only in code comments or implementation; `ocfs2_post_refcount` makes credit accounting the caller’s responsibility.
- Study notes: Use this as the map of externally consumable entrypoints; it is most useful after understanding the implementation’s lock and transaction model.

## `sources/bpf-next/fs/ocfs2/reservations.c`
- Purpose: Implements allocation reservations over a bitmap-backed cluster allocator, using an rb-tree of reserved windows plus an LRU list for reuse/cannibalization.
- Important symbols: Global `resv_lock` serializes reservation-map mutations; `ocfs2_resv_window_bits()` derives window size from `osb_resv_level` and directory-vs-file policy; `ocfs2_resv_insert()`, `ocfs2_find_resv_lhs()`, and `__ocfs2_resv_find_window()` manage placement in the reservation rb-tree; `ocfs2_resmap_find_free_bits()` scans the underlying disk bitmap for the best free run inside a gap; `ocfs2_cannibalize_resv()` steals space from the oldest reservation when no gap is available; `ocfs2_resmap_resv_bits()` and `ocfs2_resmap_claimed_bits()` are the external acquire/consume interface.
- Dependencies/configuration: Uses `osb->osb_resv_level` and `osb->osb_dir_resv_level`; debug builds enable `OCFS2_CHECK_RESERVATIONS`, which validates ordering, overlap, and bitmap consistency.
- Integration role: Provides locality and fragmentation reduction for cluster allocation by keeping per-inode windows instead of repeated global free-space scans.
- Risks: Correctness assumes the caller always reports claimed bits back through `ocfs2_resmap_claimed_bits()`; the cannibalization path trades fairness for simplicity; all algorithms reason over an external live bitmap pointer, so stale bitmap state would poison reservation quality.
- Study notes: The main flow is `ocfs2_resmap_resv_bits()` to choose a window, allocator consumes from the front, then `ocfs2_resmap_claimed_bits()` shrinks/discards the reservation and updates reuse history.

## `sources/bpf-next/fs/ocfs2/reservations.h`
- Purpose: Defines the reservation data structures and public APIs used by OCFS2 allocation code.
- Important symbols: `struct ocfs2_alloc_reservation` stores current window, last allocation history, LRU linkage, and type flags; `struct ocfs2_reservation_map` owns the rb-tree, backing bitmap pointer, and LRU list; flags `OCFS2_RESV_FLAG_TMP` and `OCFS2_RESV_FLAG_DIR` affect window behavior.
- Dependencies/configuration: Exposes `OCFS2_DEFAULT_RESV_LEVEL`, `OCFS2_MAX_RESV_LEVEL`, and `OCFS2_MIN_RESV_LEVEL` as tuning bounds assumed by `reservations.c`.
- Integration role: Thin ABI between allocator users and the reservation engine.
- Risks: Comments imply semantic requirements that callers must follow, especially around restart/uninit and reporting consumed bits.
- Study notes: Read alongside `reservations.c`; on its own, this file mostly defines state layout and API expectations.

## `sources/bpf-next/fs/ocfs2/resize.c`
- Purpose: Supports online filesystem growth by extending the last bitmap group or adding a new group descriptor, then updating inode/superblock metadata and backup superblocks.
- Important symbols: `ocfs2_calc_new_backup_super()` marks newly covered backup-super locations in a bitmap group; `ocfs2_update_last_group_and_inode()` is the transactional core for extending the final group and its bitmap inode totals; `ocfs2_update_super_and_backups()` writes the primary superblock last and then mirrors to backups; `ocfs2_group_extend()` grows only the tail of the existing last group; `ocfs2_verify_group_and_input()` / `ocfs2_check_new_group()` validate a new group descriptor; `ocfs2_group_add()` links a new group into the global bitmap chain.
- Dependencies/configuration: Requires OCFS2 global bitmap system inode, group descriptor validation, journal credits, backup-super compatible feature checks, and cluster/inode locking. Rejects operation in emergency/readonly state.
- Integration role: This is the filesystem-resize metadata path for OCFS2’s allocation structures, not generic VFS resizing.
- Risks: Ordering is deliberate: group/inode metadata is journaled first, superblock last; partial failures can leave backup supers stale and rely on fsck; input validation for `group_add` is strict because malformed group descriptors would corrupt allocator topology.
- Study notes: Distinguish the two operations: `group_extend` fills spare capacity in the current last group, while `group_add` links an entirely new group. The comments and rollback paths show what metadata must stay mutually consistent.

## `sources/bpf-next/fs/ocfs2/resize.h`
- Purpose: Declares the two resize entrypoints.
- Important symbols: `ocfs2_group_extend()` and `ocfs2_group_add()`.
- Dependencies/configuration: Minimal header; callers must provide an inode context and, for add, a validated `struct ocfs2_new_group_input`.
- Integration role: Public resize API surface within OCFS2.
- Risks: None in the header itself; all meaningful constraints live in `resize.c`.
- Study notes: This file is only a declaration shim.

## `sources/bpf-next/fs/ocfs2/slot_map.c`
- Purpose: Manages the cluster slot map that assigns node numbers to OCFS2 slots, including old and extended on-disk formats, in-memory caching, refresh, claim, and release.
- Important symbols: `struct ocfs2_slot_info` caches the slot-map inode, mapped blocks, and decoded slot array; `ocfs2_update_slot_info_old()` / `_extended()` decode on-disk formats; `ocfs2_refresh_slot_info()` rereads all slot-map blocks with validation; `ocfs2_update_disk_slot()` writes a changed slot back; `ocfs2_init_slot_info()` maps the system file into memory; `ocfs2_find_slot()` claims a slot for the current node, preferring an existing or preferred slot; `ocfs2_put_slot()` clears and persists the slot during teardown.
- Dependencies/configuration: Uses `ocfs2_uses_extended_slot_map(osb)` to choose format, extent mapping to locate slot-map blocks, `osb->osb_lock` for in-memory serialization, and direct block writes for persistence.
- Integration role: Central mount-time cluster membership bookkeeping. Many other OCFS2 per-slot system files depend on a stable `osb->slot_num`.
- Risks: In-memory and on-disk slot state can diverge if the writeback of a newly claimed slot fails; the code explicitly invalidates the local cached slot on write failure to avoid clobbering another node later; old-format updates rewrite the whole slot block, not just one slot.
- Study notes: The main lifecycle is `ocfs2_init_slot_info()` -> `ocfs2_find_slot()` on mount, periodic `ocfs2_refresh_slot_info()` when needed, then `ocfs2_put_slot()` on unmount.

## `sources/bpf-next/fs/ocfs2/slot_map.h`
- Purpose: Declares slot-map lifecycle and lookup APIs.
- Important symbols: init/free, find/put, refresh, node-to-slot, slot-to-node, and explicit slot clearing helpers.
- Dependencies/configuration: Assumes `struct ocfs2_super` as the owning context.
- Integration role: Small interface layer for code that needs current slot ownership or mount/unmount slot management.
- Risks: Header-only; semantic risks are in callers that use slot numbers without refresh/locking.
- Study notes: Best read after `slot_map.c`; the naming is straightforward.

## `sources/bpf-next/fs/ocfs2/stack_o2cb.c`
- Purpose: Bridges OCFS2’s generic cluster stack abstraction to the classic `o2cb` stack and `o2dlm` lock manager.
- Important symbols: `flags_to_o2dlm()` translates OCFS2 DLM flags to `o2dlm`; `status_map[]` and `dlm_status_to_errno()` normalize `o2dlm` statuses into errno values expected by OCFS2; AST wrappers (`o2dlm_lock_ast_wrapper`, `o2dlm_blocking_ast_wrapper`, `o2dlm_unlock_ast_wrapper`) dispatch lock callbacks into OCFS2’s protocol layer; `o2cb_cluster_check()` verifies heartbeat plus network connectivity before joining a domain; `o2cb_cluster_connect()` registers the DLM domain and eviction callback; `o2cb_stack_ops` and `o2cb_stack` register the plugin.
- Dependencies/configuration: Tightly coupled to `cluster/nodemanager.h`, heartbeat, TCP, and DLM APIs from the o2cb stack; compile-time `#error` checks enforce lock-mode enum parity between OCFS2 and o2dlm.
- Integration role: This file is the runtime backend behind OCFS2 locking and recovery when mounted with the classic cluster stack. It supplies lock/unlock operations, node identity, LVB access, and eviction notification.
- Risks: Error translation is semantically important because dlmglue depends on distinct errno meanings for cancel/trylock cases; connectivity checks are intentionally racy but improve diagnosability; the unlock AST path special-cases `DLM_CANCELGRANT` to avoid a double-completion race.
- Study notes: Start with `o2cb_stack_ops` to see the exported contract, then inspect the errno/status mapping and `o2cb_cluster_check()` because they explain most behavior OCFS2 higher layers will observe.
