## `sources/bpf-next/fs/ocfs2/inode.c`
- Purpose: core OCFS2 inode lifecycle implementation for lookup/load, VFS population, eviction/delete, on-disk inode validation, and inode metadata-cache glue.
- Important symbols/config: `ocfs2_iget()` / `ocfs2_ilookup()` drive cache lookup and `I_NEW` initialization; `ocfs2_populate_inode()` maps `ocfs2_dinode` into VFS state and picks ops tables based on mode and `OCFS2_MOUNT_LOCALFLOCKS` / `ocfs2_mount_local()` / plock support; `ocfs2_mark_inode_dirty()` and `ocfs2_refresh_inode()` synchronize VFS and disk inode fields; `ocfs2_validate_inode_block()` plus filecheck variants implement ECC/signature/generation/block-number checks and limited repair.
- Dependencies/integration: heavily coupled to DLM locking (`ocfs2_inode_lock`, open locks), JBD2 journaling (`ocfs2_start_trans`, `ocfs2_journal_access_di`), orphan handling, xattrs, refcount trees, truncate log, quota, and extent-map/cache layers; exports `ocfs2_inode_caching_ops` for generic metadata-cache code.
- Risks/study notes: deletion path is race-heavy and cluster-aware (`ocfs2_query_inode_wipe`, orphan recovery coordination, `OCFS2_INODE_DELETED`); `ocfs2_read_locked_inode()` has different raw-read vs locked-read validation paths; `CONFIG_LOCKDEP` assigns lock classes for system inodes; filecheck “repair” only fixes a narrow set of inode-block inconsistencies.

## `sources/bpf-next/fs/ocfs2/inode.h`
- Purpose: defines `struct ocfs2_inode_info`, inode-private flags, and the public inode API used across OCFS2.
- Important symbols/config: `ocfs2_inode_info` embeds three cluster lock resources, allocation/xattr semaphores, metadata cache, extent map, reservation state, transaction ids for fsync/datasync, and orphan/deferred-IO tracking; `OCFS2_INODE_*` flags encode system-file, deleted, maybe-orphaned, direct-IO orphan, and orphan-dir-skip state.
- Dependencies/integration: ties VFS `struct inode` to OCFS2 via `OCFS2_I()` and `INODE_CACHE()`; exports helpers for `ocfs2_iget()`, revalidation, mark-dirty, read/validate inode blocks, and reflink detection via `ocfs2_is_refcount_inode()`.
- Risks/study notes: many fields are lock-sensitive (`ip_lock`, `ip_alloc_sem`, `ip_io_mutex`); `ocfs2_inode_sector_count()` derives `i_blocks` from cluster size assumptions; `OCFS2_FI_FLAG_*` alter `ocfs2_iget()` behavior for system files, orphan recovery, and filecheck modes.

## `sources/bpf-next/fs/ocfs2/ioctl.c`
- Purpose: OCFS2 ioctl and file-attribute entrypoint, including fs geometry/info queries, allocator stats, reflink, trim, group growth, reserved-space ops, and move-extents.
- Important symbols/config: `ocfs2_fileattr_get/set()` translate VFS fileattr flags to `ip_attr`; `ocfs2_info_handle_*()` services the `OCFS2_IOC_INFO` multiplexed ABI using `ir_magic`, `ir_code`, and `ir_size`; `ocfs2_ioctl()` dispatches `OCFS2_IOC_*`, `FITRIM`, and `OCFS2_IOC_MOVE_EXT`; `CONFIG_COMPAT` adds 32-bit pointer handling in `ocfs2_compat_ioctl()`.
- Dependencies/integration: pulls live state from inode/super/journal, system inodes, global bitmap/group descriptors, and move-extents/reflink implementations; coherent vs non-coherent info scans either take cluster locks or read raw blocks directly.
- Risks/study notes: userspace ABI validation is per-request and size-sensitive; non-coherent free-space scans intentionally bypass some normal validation/locking and clamp bad `bg_bits`; request-array handling (`oi_requests`) is pointer-chasing code worth auditing for compat and partial-fill behavior.

## `sources/bpf-next/fs/ocfs2/ioctl.h`
- Purpose: header for the exported ioctl/fileattr hooks used by the OCFS2 file/inode operation tables.
- Important symbols/config: declares `ocfs2_fileattr_get()`, `ocfs2_fileattr_set()`, `ocfs2_ioctl()`, and `ocfs2_compat_ioctl()`.
- Dependencies/integration: thin interface layer between VFS operations and `ioctl.c`.
- Risks/study notes: no policy here; ABI behavior lives entirely in `ioctl.c`.

## `sources/bpf-next/fs/ocfs2/journal.c`
- Purpose: wraps JBD2 for OCFS2 transactions, metadata checksum triggers, journal load/shutdown, node recovery, orphan scanning, and async post-recovery cleanup.
- Important symbols/config: transaction API centers on `ocfs2_start_trans()`, `ocfs2_commit_trans()`, `ocfs2_extend_trans()`, `ocfs2_assure_trans_credits()`, and `ocfs2_journal_dirty()`; recovery flow uses `ocfs2_recovery_thread()`, `__ocfs2_recovery_thread()`, `ocfs2_replay_journal()`, `ocfs2_recover_node()`, and `ocfs2_complete_recovery()`; checksum triggers are installed by `ocfs2_initialize_journal_triggers()` and `__ocfs2_journal_access()`.
- Dependencies/integration: tightly integrated with JBD2, DLM/super locks, system journal/localalloc/truncate/orphan/quota files, delayed workqueues, and inode metadata caches; replay-generation tracking avoids replaying a slot already recovered by another node.
- Risks/study notes: recovery is multi-phase and asynchronous by design, so slot state lives across `recovery_map`, `replay_map`, workqueue cleanup, and orphan scans; `j_trans_barrier` and `j_num_trans` gate shutdown/checkpointing; mount-local and clustered modes diverge in commit-thread and lock behavior; many paths degrade to readonly/abort on metadata IO inconsistency.

## `sources/bpf-next/fs/ocfs2/journal.h`
- Purpose: declares journal/recovery APIs, journal state structs, checkpoint helpers, and the transaction-credit model used across OCFS2 metadata operations.
- Important symbols/config: `struct ocfs2_journal` stores JBD2 state, inode/buffer, transaction counters, barrier, and recovery cleanup work; inline helpers manage monotonically increasing `j_trans_id`, cache-object checkpoint state, and inode “newness”; large credit macros encode expected metadata cost for unlink/rename/xattr/refcount/extend/etc.
- Dependencies/integration: used by almost every metadata mutator; exposes typed `ocfs2_journal_access_*()` entrypoints so callers get the correct checksum trigger for each on-disk structure class.
- Risks/study notes: comments explicitly warn about the `journal_access`/`journal_dirty` contract and transaction restarts; credit macros are worst-case budgeting, not exact accounting; checkpoint helpers rely on cache objects recording the last transaction touching them.

## `sources/bpf-next/fs/ocfs2/localalloc.c`
- Purpose: implements OCFS2’s node-local allocation window, including sizing heuristics, load/shutdown/recovery, bit reservation/claim/free, and window sliding back to the global bitmap.
- Important symbols/config: `ocfs2_la_default_mb()` and `ocfs2_la_set_sizes()` compute default/max window sizes from block/cluster geometry; `ocfs2_load_local_alloc()`, `ocfs2_shutdown_local_alloc()`, `ocfs2_begin_local_alloc_recovery()`, and `ocfs2_complete_local_alloc_recovery()` manage lifecycle and crash recovery; allocation fast path is `ocfs2_reserve_local_alloc_bits()` + `ocfs2_claim_local_alloc_bits()` / `ocfs2_free_local_alloc_bits()`.
- Dependencies/integration: relies on local-alloc and global-bitmap system inodes, reservation-map helpers, journal transactions, global bitmap cluster alloc/free, and background throttling via delayed work.
- Risks/study notes: window size/state are intentionally read semi-optimistically and rechecked under stronger locking later; fragmentation or ENOSPC causes adaptive throttling/disable via `ocfs2_recalc_la_window()`; correctness hinges on clearing local state before syncing free bits back to the main bitmap to avoid double-free after errors.

## `sources/bpf-next/fs/ocfs2/localalloc.h`
- Purpose: public interface for local allocator lifecycle and bit-claim APIs.
- Important symbols/config: exports load/shutdown, sizing helpers, recovery entrypoints, decision helper `ocfs2_alloc_should_use_local()`, claim/free APIs, and the delayed re-enable worker.
- Dependencies/integration: used by suballocator, recovery, and extent-move code.
- Risks/study notes: header shows local alloc is optional/stateful and can be bypassed entirely depending on runtime geometry/state.

## `sources/bpf-next/fs/ocfs2/locks.c`
- Purpose: clustered userspace file-locking support for flock and POSIX locks.
- Important symbols/config: `ocfs2_flock()` routes BSD locks either to plain VFS locking in local mode or to cluster-aware `ocfs2_do_flock()` / `ocfs2_do_funlock()`; `ocfs2_lock()` forwards POSIX byte-range locks to `ocfs2_plock()` keyed by inode block number.
- Dependencies/integration: uses `struct ocfs2_file_private` flock lock resource, `ocfs2_file_lock/unlock()`, and DLM plock connection state; mount options `OCFS2_MOUNT_LOCALFLOCKS` and `ocfs2_mount_local()` disable cluster flocking.
- Risks/study notes: flock conversion is explicitly non-atomic because an existing cluster lock may be dropped before reacquiring at a new level; per-file `fp_mutex` is the main serialization point.

## `sources/bpf-next/fs/ocfs2/locks.h`
- Purpose: declarations for OCFS2 flock and POSIX lock hooks.
- Important symbols/config: exposes `ocfs2_flock()` and `ocfs2_lock()`.
- Dependencies/integration: consumed by file operation tables.
- Risks/study notes: behavior complexity is entirely in `locks.c`.

## `sources/bpf-next/fs/ocfs2/mmap.c`
- Purpose: clustered mmap fault and `page_mkwrite` support, ensuring writable faults cooperate with OCFS2 cluster locking and allocation rules.
- Important symbols/config: `ocfs2_fault()` wraps `filemap_fault()` with signal blocking; `ocfs2_page_mkwrite()` takes inode cluster lock plus `ip_alloc_sem` and delegates to `__ocfs2_page_mkwrite()`, which uses `ocfs2_write_begin_nolock()` / `ocfs2_write_end_nolock()` to allocate the full page (or tail page) before writeback; `ocfs2_mmap_prepare()` installs `ocfs2_file_vm_ops`.
- Dependencies/integration: depends on mmap/writeback helpers, inode/data locks, and atime-lock acquisition before installing vm ops.
- Risks/study notes: code explicitly handles races where the folio no longer belongs to the mapping due to truncation/downconvert; writable faults serialize against truncate and remote lock conversion, so this path is lock-heavy and signal-sensitive.

## `sources/bpf-next/fs/ocfs2/mmap.h`
- Purpose: declaration for mmap preparation hook.
- Important symbols/config: exposes `ocfs2_mmap_prepare(struct vm_area_desc *desc)`.
- Dependencies/integration: likely wired into file mmap ops elsewhere.
- Risks/study notes: no policy in header; implementation always installs OCFS2 vm ops even when atime locking fails.

## `sources/bpf-next/fs/ocfs2/move_extents.c`
- Purpose: online extent relocation/defragmentation engine behind `OCFS2_IOC_MOVE_EXT`, with support for best-effort goal moves and threshold-based auto-defrag.
- Important symbols/config: `struct ocfs2_move_extents_context` carries inode, range, extent tree, allocator contexts, refcount location, and deferred deallocs; core movers are `__ocfs2_move_extent()`, `ocfs2_defrag_extent()`, `ocfs2_move_extent()`, and `__ocfs2_move_extents_range()`; goal validation/probing is done by `ocfs2_validate_and_adjust_move_goal()`, `ocfs2_find_victim_alloc_group()`, and `ocfs2_probe_alloc_group()`.
- Dependencies/integration: touches nearly every metadata subsystem relevant to extents: inode/rw locks, journaling, truncate log, local/global allocators, refcount trees for reflinked extents, extent cache invalidation, and writeback sync after COW-style duplication.
- Risks/study notes: operations are deliberately partial in some modes and return moved length/new offset even on failure; goal validation is only best-effort because bitmap state can change later; refcounted extents add extra lock/credit complexity; after extent replacement the code explicitly truncates extent-map cache to avoid stale flags.

## `sources/bpf-next/fs/ocfs2/move_extents.h`
- Purpose: public prototype for move-extents ioctl handling.
- Important symbols/config: exports `ocfs2_ioctl_move_extents()`.
- Dependencies/integration: called from `ioctl.c` for `OCFS2_IOC_MOVE_EXT`.
- Risks/study notes: header is minimal; all ABI and locking semantics are in `move_extents.c`.
