## `sources/bpf-next/fs/xfs/xfs_healthmon.c`
- Purpose: implements XFS live health monitoring as an anon-inode FD that streams filesystem health events to userspace. Core entry points are `xfs_ioc_health_monitor`, `xfs_healthmon_read_iter`, `xfs_healthmon_poll`, `xfs_healthmon_release`, and the `xfs_healthmon_report_*` producers.
- Important symbols/config: `DETACHED_MOUNT_COOKIE`, `XFS_HEALTHMON_MAX_EVENTS`, `XFS_HEALTHMON_MAX_OUTBUF`; lifetime is managed with `refcount_t`, RCU (`mp->m_healthmon`), `xfs_healthmon_lock`, and `hm->lock`. Event coalescing happens in `xfs_healthmon_merge_events`; UAPI translation happens in `xfs_healthmon_format_v0` via `domain_map`, `type_map`, and `shutdown_map`.
- Dependencies/integration/risks: depends on mount health hooks (`xfs_health*`), `fserror_event`, anon inode/file ops, wait queues, and ioctl plumbing. It is the bridge from internal corruption/media/shutdown/file-I/O signals to a userspace daemon. Study the detach/unmount path carefully: it uses a weak mount cookie, preallocated unmount event, and wakeups to avoid pinning the mount; also note the subtle coupling between internal event size checks in `xfs_healthmon_format_pop` and the exported V0 record size.

## `sources/bpf-next/fs/xfs/xfs_healthmon.h`
- Purpose: declares the in-kernel health monitor object, internal queued event format, event/domain enums, and the reporting/ioctl APIs.
- Important symbols/config: `struct xfs_healthmon` stores weak mount identity (`mount_cookie`), queue state (`first_event`/`last_event`), output-buffer cursors, wait queue, verbosity bit, and total/lost counters. `struct xfs_healthmon_event` is a tagged union for lost/fs/group/inode/shutdown/media/file-range payloads.
- Dependencies/integration/risks: this header is the contract between producers in XFS and the monitor implementation in `xfs_healthmon.c`. The buffer fields are explicitly protected by `inode_lock`, while queue/counter fields use `hm->lock`; understanding that split is key when reading the implementation.

## `sources/bpf-next/fs/xfs/xfs_hooks.c`
- Purpose: thin wrapper around Linux blocking notifier chains for XFS live hooks.
- Important symbols/config: `xfs_hooks_init`, `xfs_hooks_add`, `xfs_hooks_del`, `xfs_hooks_call`; `xfs_hooks_add` asserts `struct xfs_hook.nb` is at offset 0.
- Dependencies/integration/risks: depends directly on `blocking_notifier_*` APIs and provides a small XFS-facing abstraction. There is little local policy here; the interesting behavior is controlled by the header’s config/static-key machinery.

## `sources/bpf-next/fs/xfs/xfs_hooks.h`
- Purpose: declares the hook abstraction and compiles it away when `CONFIG_XFS_LIVE_HOOKS` is disabled.
- Important symbols/config: `struct xfs_hooks`, `struct xfs_hook`, `xfs_hook_fn_t`, `xfs_hook_setup`; `DEFINE_STATIC_XFS_HOOK_SWITCH`, `xfs_hooks_switch_on/off`, and `xfs_hooks_switched_on` wrap static keys to avoid notifier overhead when no hooks are active.
- Dependencies/integration/risks: integration point for optional live instrumentation. The comment about `static_branch_{inc,dec}` is operationally important: callers must avoid holding locks that can conflict with reclaim/writeback because jump-label patching can take the CPU hotplug lock. In the `#else` path the API surface is intentionally reduced to no-op macros, so callers must be conditionally structured.

## `sources/bpf-next/fs/xfs/xfs_icache.c`
- Purpose: main in-core inode cache implementation: allocation/free, `xfs_iget` lookup/recycle, reclaim, speculative-preallocation/COW garbage collection, deferred inode inactivation (`inodegc`), and shrinker support.
- Important symbols/config: radix-tree tags `XFS_ICI_RECLAIM_TAG`/`XFS_ICI_BLOCKGC_TAG`; walk goals `XFS_ICWALK_RECLAIM`/`XFS_ICWALK_BLOCKGC`; `xfs_iget`, `xfs_iget_cache_hit`, `xfs_iget_cache_miss`, `xfs_reclaim_inode`, `xfs_blockgc_*`, `xfs_inodegc_*`, `xfs_icwalk*`; scan controls include `XFS_LOOKUP_BATCH`, `XFS_ICWALK_FLAG_SCAN_LIMIT`, `XFS_ICWALK_FLAG_RECLAIM_SICK`, `XFS_ICWALK_FLAG_UNION`, and `XFS_INODEGC_MAX_BACKLOG`.
- Dependencies/integration/risks: heavily tied to per-AG state (`xfs_perag`, radix tree marks, group xarray marks), workqueues, AIL pushing, reflink/quota logic, and VFS inode lifecycle. This file is central to memory-pressure behavior and reclaim correctness; study the lock/RCU choreography (`rcu_read_lock`, `pag_ici_lock`, `i_flags_lock`, inode locks) and the many `-EAGAIN` retry paths, because correctness relies on eventually re-driving races rather than blocking in hot paths.

## `sources/bpf-next/fs/xfs/xfs_icache.h`
- Purpose: public declarations for inode-cache lookup/reclaim/blockgc/inodegc APIs and the generic inode-cache walk filter structure.
- Important symbols/config: `struct xfs_icwalk` plus user-visible walk flags `XFS_ICWALK_FLAG_SYNC`, `UID`, `GID`, `PRID`, `MINFILESIZE`; `xfs_iget` flags `XFS_IGET_CREATE`, `UNTRUSTED`, `DONTCACHE`, `INCORE`, `NORETRY`; exported helpers for reclaim, blockgc, and inodegc workers.
- Dependencies/integration/risks: this is the primary control surface other XFS code uses to interact with cache lookup and background cleanup. Study note: the include guard is historically named `XFS_SYNC_H`, not an icache-specific name, which is easy to misread during navigation.

## `sources/bpf-next/fs/xfs/xfs_icreate_item.c`
- Purpose: defines the inode-create log item used to record logical inode chunk initialization for recovery.
- Important symbols/config: `xfs_icreate_log` creates and dirties an `xfs_icreate_item`; item ops are `xfs_icreate_item_size`, `xfs_icreate_item_format`, `xfs_icreate_item_release`; recovery hooks are `xlog_recover_icreate_reorder` and `xlog_recover_icreate_commit_pass2`.
- Dependencies/integration/risks: depends on the XFS log/CIL/recovery framework, inode geometry, buffer-cancel tracking, and `xfs_ialloc_inode_init`. This is on-disk log ABI-relevant code: pass2 validates AG number/block/count/length/inode size before replay, and conservatively skips replay if any cluster buffer in the chunk was cancelled.

## `sources/bpf-next/fs/xfs/xfs_icreate_item.h`
- Purpose: declares the in-memory icreate log item wrapper and the `xfs_icreate_log` API.
- Important symbols/config: `struct xfs_icreate_item` embeds `struct xfs_log_item` plus `struct xfs_icreate_log`; `xfs_icreate_cache` provides slab allocation.
- Dependencies/integration/risks: minimal header, but it exposes a log-item type whose binary format is consumed by recovery code, so changes here are tightly coupled to `xfs_log_format.h` and `xfs_icreate_item.c`.

## `sources/bpf-next/fs/xfs/xfs_inode.c`
- Purpose: core inode operations and locking: inode lock helpers, namespace ops (`lookup/create/link/remove/rename`), inode creation, inactive/free paths, truncate/free-space teardown, cluster flush, unlinked-list reload, layout-breaking, and a range of utility helpers.
- Important symbols/config: lock primitives `xfs_ilock`, `xfs_ilock_nowait`, `xfs_iunlock`, `xfs_lock_inodes`, `xfs_lock_two_inodes`; lifecycle paths `xfs_icreate`, `xfs_inactive`, `xfs_ifree`, `xfs_iflush_cluster`, `xfs_inode_reload_unlinked*`; namespace ops `xfs_create`, `xfs_create_tmpfile`, `xfs_link`, `xfs_remove`, `xfs_rename`; remap/layout helpers `xfs_ilock2_io_mmap`, `xfs_break_layouts`, `xfs_break_dax_layouts`.
- Dependencies/integration/risks: this file sits at the center of VFS/XFS integration and touches transactions, directory code, quota, reflink, AGI/AGF ordering, inode logging, DAX/layout leases, and online health marking. Main study risk is lock ordering: comments explicitly explain `IOLOCK -> MMAPLOCK -> ILOCK`, AGI-before-AGF, and inode-cluster-buffer interactions; rename/remove/free paths are especially sensitive because they mix directory updates, unlinked-list handling, and transaction roll/commit behavior.

## `sources/bpf-next/fs/xfs/xfs_inode.h`
- Purpose: declares the in-core `xfs_inode` layout, inode state flags, lock-class encoding, and many inline helpers used throughout XFS.
- Important symbols/config: `struct xfs_inode` embeds forks, dquots, log item pointer, semaphores/spinlocks, reclaim/inactivation state, unlinked-list pointers, and the VFS inode. Key flag groups are `XFS_ALL_IRECLAIM_FLAGS`, `XFS_IRECLAIM_RESET_FLAGS`, and the lock bitfields/subclass masks (`XFS_IOLOCK_*`, `XFS_MMAPLOCK_*`, `XFS_ILOCK_*`, `XFS_LOCK_SUBCLASS_MASK`).
- Dependencies/integration/risks: this header defines core invariants for most of the code in the subset. The inline helpers show which fields require `i_flags_lock` and how XFS overlays lockdep subclasses into the same `lock_flags` word; that packing is subtle and directly relevant to deadlock analysis.

## `sources/bpf-next/fs/xfs/xfs_inode_item.c`
- Purpose: implements the inode log item state machine: precommit preparation, CIL formatting, pin/unpin tracking, AIL pushing, buffer-IO completion, and flush abort/shutdown cleanup.
- Important symbols/config: `xfs_inode_item_precommit`, `xfs_inode_item_size`, `xfs_inode_item_format`, `xfs_inode_item_pin`, `xfs_inode_item_unpin`, `xfs_inode_item_push`, `xfs_inode_item_committed`, `xfs_inode_item_committing`, `xfs_buf_inode_iodone`, `xfs_iflush_abort`, `xfs_iflush_shutdown_abort`, and `xfs_inode_item_format_convert`.
- Dependencies/integration/risks: tightly integrated with the log/CIL/AIL, inode buffer attachment, and on-disk inode/log-dinode formats. This is ABI-sensitive code for journal replay and fsync semantics: `ili_fields`, `ili_last_fields`, `ili_flush_lsn`, and commit sequence numbers coordinate relogging, flushing, and datasync optimization. Study the precommit comment closely; the design intentionally delays inode-cluster-buffer pinning to preserve AGI -> AGF -> inode-buffer lock ordering.

## `sources/bpf-next/fs/xfs/xfs_inode_item.h`
- Purpose: declares the in-memory inode log item structure and flush-abort helpers.
- Important symbols/config: `struct xfs_inode_log_item` stores the common log item, pointer back to the inode, per-transaction dirty flags, flush-state lock, logged-field bitsets, flush LSN, and commit/datasync sequence numbers; `xfs_inode_clean` is the fast predicate used widely in reclaim/flush code.
- Dependencies/integration/risks: this header captures the key logging state that bridges inode dirtying, CIL insertion, buffer flush, and fsync behavior. The split between `ili_dirty_flags`, `ili_fields`, and `ili_last_fields` is the main thing to internalize before reading the implementation.
