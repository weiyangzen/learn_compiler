## `sources/bpf-next/fs/xfs/xfs_log_recover.c`
Purpose: mount-time XFS log recovery. It discovers log head/tail, detects partial/torn writes, replays committed transactions in two passes, then finishes deferred-intent and inode-unlink cleanup.

Important symbols/configuration:
- Low-level log I/O helpers: `xlog_verify_bno`, `xlog_alloc_buffer`, `xlog_do_io`, `xlog_bread`, `xlog_bwrite`.
- Head/tail discovery: `xlog_find_zeroed`, `xlog_find_head`, `xlog_find_tail`, `xlog_find_cycle_start`, `xlog_find_verify_log_record`.
- Integrity handling: `xlog_header_check_*`, `xlog_verify_head`, `xlog_verify_tail`, `xlog_valid_rec_header`, `xlog_recover_process` CRC path.
- Replay engine: `xlog_do_recovery_pass`, `xlog_do_log_recovery`, transaction assembly via `xlog_recover_*trans*` and `xlog_recover_process_ophdr`.
- Post-replay cleanup: `xlog_recover_process_intents`, `xlog_recover_process_iunlinks`, `xfs_reflink_recover_cow`.
- Item dispatch is table-driven through `xlog_recover_item_ops[]`.

Dependencies/integration:
- Deeply coupled to XFS log format, mount state, AIL, buffer cache, transactions, defer ops, quota, inode cache, reflink, AGI/unlinked inode handling.
- Main entrypoints are `xlog_recover`, `xlog_recover_finish`, and `xlog_recover_cancel`; these are part of the mount/log startup path.

Risks:
- Wraparound math and sector alignment are subtle; many helpers assume log-relative block arithmetic is exact.
- Recovery tolerates legacy cases (IRIX headers, zero CRC mkfs records, old padding bug), which complicates corruption detection.
- Partial transaction assembly across op headers and records is error-prone; freeing/commit ordering matters.
- Replay failures can leave delayed-write buffers or deferred intents around, so shutdown/cancel paths are critical.

Study notes:
- Follow the control flow `xlog_recover -> xlog_find_tail -> xlog_do_recover -> xlog_recover_finish`.
- Distinguish the three passes: head/tail verification, recovery pass1/pass2, then deferred-intent/iunlink cleanup.
- The “torn write” policy is CRC-based and bounded by `XLOG_MAX_ICLOGS`, not a generic corruption proof.

## `sources/bpf-next/fs/xfs/xfs_message.c`
Purpose: central XFS printk/assertion helpers.

Important symbols/configuration:
- `xfs_printk_level` formats mount-scoped messages and optionally dumps a stack on high-severity errors.
- `_xfs_alert_tag` can turn selected alerts into `BUG()` via `xfs_panic_mask`.
- `asswarn` / `assfail` back the XFS assertion macros.
- `xfs_buf_alert_ratelimited` uses per-buftarg rate limiting.
- `xfs_warn_experimental` emits one-time warnings keyed by mount opstate bits.

Dependencies/integration:
- Consumes `struct xfs_mount`, global error/panic tunables, and kernel printk / ratelimit APIs.
- Used by virtually all XFS subsystems via macros from `xfs_message.h`.

Risks:
- Escalation behavior depends on runtime globals, so identical code paths can warn or BUG depending on configuration.
- `xfs_warn_experimental` assumes enum/table alignment; enforced with `BUILD_BUG_ON`.

Study notes:
- This file is policy, not just formatting: panic conversion and stack trace emission live here.
- Experimental feature warnings are latched through mount opstate bits, not static globals.

## `sources/bpf-next/fs/xfs/xfs_message.h`
Purpose: public logging/assertion macro layer for XFS.

Important symbols/configuration:
- Severity wrappers: `xfs_emerg` through `xfs_debug`.
- `xfs_alert_tag` exposes tagged alert escalation.
- `xfs_printk_ratelimited` and `xfs_printk_once` build the rate-limited / once-only families.
- Declares assertion helpers, `xfs_hex_dump`, buffer alert helper, and experimental feature enum.

Dependencies/integration:
- Pulls in `linux/once_lite.h`; relies on kernel printk indexing via `printk_index_subsys_emit`.
- Included widely through `xfs_platform.h`.

Risks:
- Debug logging compiles away outside `DEBUG`.
- Macros hide side effects and control-flow; callers need to know whether evaluation is conditional or one-shot.

Study notes:
- The header establishes the canonical logging API; most code never calls `printk` directly.
- The experimental feature enum is tightly coupled to the warning table in `xfs_message.c`.

## `sources/bpf-next/fs/xfs/xfs_mount.c`
Purpose: primary mount/unmount lifecycle implementation plus several mount-wide resource/accounting helpers.

Important symbols/configuration:
- UUID uniqueness tracking: `xfs_uuid_mount`, `xfs_uuid_unmount`, global xarray/mutex.
- Superblock ingest: `xfs_readsb`, `xfs_sb_validate_fsb_count`, feature initialization, quiet vs loud verifier choice.
- Geometry/setup: `xfs_validate_new_dalign`, `xfs_update_alignment`, `xfs_mount_setup_inode_geom`, btree maxlevel calculators.
- Mount orchestration: `xfs_mountfs` performs setup, log mount/recovery, inode initialization, quota bring-up, zone/realtime setup, reserve pools, atomic write limit setup.
- Unmount orchestration: `xfs_unmountfs`, `xfs_unmount_flush_inodes`, `xfs_unmount_check`.
- Global counters/state: `xfs_check_summary_counts`, `xfs_dec_freecounter`, `xfs_add_freecounter`, `xfs_set_max_atomic_write_opt`, incompat log feature add/clear helpers.

Dependencies/integration:
- This is the integration hub for log recovery, quota, rt devices, per-AG structures, inodegc, background GC, scrub stats, sysfs, zoned mode, and superblock persistence.
- It relies heavily on `struct xfs_mount` state from `xfs_mount.h`.

Risks:
- Error unwinding in `xfs_mountfs` is long and order-sensitive; partial initialization states matter.
- Mount-time mutation of superblock fields/features must stay consistent with both in-core and on-disk representations.
- Free-space accounting mixes percpu counters, reserve pools, and “unavailable” metadata space; ENOSPC edge behavior is intentionally conservative.
- Read-only mounts still do recovery, then transition to fully clean read-only state later.

Study notes:
- Read `xfs_mountfs` as a staged pipeline: superblock/geometry -> devices/perag -> log recovery -> root/rt/quota -> finish recovery -> reserve pools.
- The atomic write limit code is more than option parsing; it enforces reflink/device/group-size constraints and reservation feasibility.

## `sources/bpf-next/fs/xfs/xfs_mount.h`
Purpose: core mount structure and mount-wide feature/state API.

Important symbols/configuration:
- `struct xfs_mount` holds superblock copy, device targets, log/AIL pointers, inode pointers, geometry, counters, workqueues, feature/opstate bits, health, reservations, and per-group geometry.
- `struct xfs_groups` describes AG/RTG sparse address-space geometry and atomic write unit limits.
- `struct xfs_freecounter` tracks percpu free counts plus reserved pools.
- Feature bit APIs are generated by `__XFS_HAS_FEAT`, `__XFS_ADD_FEAT`, `__XFS_HAS_V4_FEAT`.
- Operational state bits are exposed through `__XFS_IS_OPSTATE`.
- Declares mount/unmount/sb/counter helpers and shutdown reason flags.

Dependencies/integration:
- This header is the contract for nearly all XFS subsystems; `xfs_platform.h` includes it indirectly.
- It encodes feature policy across v4/v5 superblock behavior, mount options, and runtime state.

Risks:
- Feature bits and opstate bits are separate mechanisms; mixing them incorrectly would corrupt semantics.
- `m_opstate` requires atomic bitops only.
- `struct xfs_mount` layout intentionally separates read-mostly and hot fields; careless edits can hurt cache behavior.

Study notes:
- Distinguish three layers: on-disk feature flags mirrored into `m_features`, runtime state in `m_opstate`, and derived geometry/counters.
- Many inline helpers are semantic gates used throughout recovery, mount, and allocation code.

## `sources/bpf-next/fs/xfs/xfs_mru_cache.c`
Purpose: generic MRU cache with time-bucketed expiration and delayed-work reaping.

Important symbols/configuration:
- `struct xfs_mru_cache` combines radix-tree lookup, an array of list buckets, a reap list, timing metadata, and a delayed-work reaper.
- `_xfs_mru_cache_migrate` advances time buckets and moves expired groups to the reap list.
- `_xfs_mru_cache_list_insert` places touched/inserted elements into the current MRU bucket and schedules reaping.
- `_xfs_mru_cache_clear_reap_list` deletes expired entries from the radix tree and invokes the client free callback outside the spinlock.
- Public lifecycle/API: `xfs_mru_cache_init/uninit/create/destroy/insert/remove/delete/lookup/done`.

Dependencies/integration:
- Uses radix trees, doubly linked lists, delayed work, and a dedicated global workqueue `xfs_mru_reap_wq`.
- Clients supply `xfs_mru_cache_elem` embedding and a free callback.

Risks:
- `lookup` returns with the internal spinlock still held; callers must pair with `xfs_mru_cache_done` and must not sleep first.
- Timing is bucket-granular; entries can live longer than nominal lifetime by up to one bucket interval.
- Reap scheduling and lock dropping in `_clear_reap_list` are subtle but necessary to avoid freeing under spinlock.

Study notes:
- The design trades exact per-entry deadlines for O(1) list maintenance and grouped expiration.
- Bucket migration, not per-entry timestamps, is the central concept.

## `sources/bpf-next/fs/xfs/xfs_mru_cache.h`
Purpose: public API for the MRU cache helper.

Important symbols/configuration:
- `struct xfs_mru_cache_elem` is the client-embedded node (`list_node`, `key`).
- `xfs_mru_cache_free_func_t` is the element destructor callback.
- Declares cache lifecycle and CRUD/lookup APIs.

Dependencies/integration:
- Consumers embed `xfs_mru_cache_elem` inside their own objects and register a free callback.

Risks:
- API shape exposes the lock-carrying `lookup` / `done` discipline implicitly; misuse can deadlock or sleep under spinlock.
- Elements must not be inserted multiple times with the same embedded node.

Study notes:
- Small header, but the ownership contract is important: removal returns the element without freeing; delete frees via callback.

## `sources/bpf-next/fs/xfs/xfs_notify_failure.c`
Purpose: DAX media-failure notification handling for XFS data/log/rt devices.

Important symbols/configuration:
- Range translation helpers: `xfs_dax_translate_range`, `xfs_failure_pgoff`, `xfs_failure_pgcnt`.
- `xfs_dax_failure_fn` walks rmap owners, kills DAX mappings/process access, invalidates pages for pre-remove, and reports data loss to VFS.
- `xfs_dax_notify_logdev_failure` treats log-device failures as fatal corruption unless in pre-remove mode.
- `xfs_dax_notify_dev_failure` freezes the fs for pre-remove, queries rmapbt/rtrmapbt over the failed range, notifies affected mappings, and may force shutdown.
- Entry hook: `xfs_dax_notify_failure`; exported ops instance at file end.

Dependencies/integration:
- Depends on DAX holder callbacks, VFS freeze/thaw, memory-failure helpers, rmap/rtrmap btrees, inode lookup, health monitor reporting, and shutdown machinery.
- Requires rmapbt support for data/rt owner attribution.

Risks:
- Failure handling intentionally continues through some errors to maximize notification coverage, then may shut the fs down.
- Pre-remove and “hard failure” semantics differ significantly.
- Range/device translation must be exact; off-by-one bugs would misreport or miss affected extents.

Study notes:
- The core pattern is: translate physical range -> locate owners through rmap -> notify/kill/invalidate -> possibly freeze/shutdown.
- Metadata owners in a failed range are treated as shutdown-worthy unless this is a pre-remove path.

## `sources/bpf-next/fs/xfs/xfs_notify_failure.h`
Purpose: declaration for XFS DAX failure-notification registration.

Important symbols/configuration:
- Exports `xfs_dax_holder_operations`.

Dependencies/integration:
- Meant to be consumed by code that wires XFS into DAX holder registration.

Risks:
- Minimal header; behavior is entirely in the `.c` file.

Study notes:
- This is a thin ABI surface for the DAX callback table.

## `sources/bpf-next/fs/xfs/xfs_platform.h`
Purpose: platform/kernel adaptation layer and broad umbrella include for XFS.

Important symbols/configuration:
- Pulls in kernel headers, core XFS headers, and defines XFS scalar typedefs (`xfs_off_t`, `xfs_ino_t`, `xfs_daddr_t`, etc.).
- Configuration-derived debug/warn macros (`DEBUG`, `DEBUG_EXPENSIVE`, `XFS_ASSERT_FATAL`, `XFS_WARN`).
- Assertion/corruption helpers: `ASSERT`, `ASSERT_ALWAYS`, `XFS_IS_CORRUPT`.
- Common utility macros/functions: `howmany`, rounding helpers, `log2_if_power2`, `mask64_if_power2`, `kmem_to_page`.
- Device and runtime shims: `xfs_rw_bdev`, `current_cpu`, sysctl aliases, endian/native-host handling.
- Defines `STATIC` as `static noinline`, which shapes many functions in this subset.

Dependencies/integration:
- Nearly every XFS source file includes this first; it centralizes common environment assumptions.
- Bridges Linux kernel APIs with XFS-local conventions.

Risks:
- This header has high blast radius: changing macros or included headers can affect the whole filesystem.
- `XFS_IS_CORRUPT` has side effects beyond boolean evaluation because it reports corruption.

Study notes:
- Treat it as policy plus portability glue, not a passive include file.
- Many debugging and corruption-reporting behaviors originate here.

## `sources/bpf-next/fs/xfs/xfs_pnfs.c`
Purpose: pNFS block-layout support for XFS, including layout breakage, block mapping, and commit back into filesystem metadata.

Important symbols/configuration:
- `xfs_break_leased_layouts` coordinates with VFS `break_layout`, potentially dropping/reacquiring XFS IO locks.
- `xfs_fs_get_uuid` exposes filesystem UUID plus on-disk offset for client device identity.
- `xfs_fs_map_blocks` hands block layouts to pNFS clients, flushing/invalidation local pagecache, allocating blocks for writes if necessary, and forcing log persistence.
- `xfs_fs_map_update_inode` updates timestamps/SUID/SGID/prealloc state in a synchronous transaction.
- `xfs_fs_commit_blocks` converts unwritten extents, validates size extension, updates inode timestamps/size, and commits synchronously.
- `xfs_pnfs_validate_isize` ensures size growth lands in fully allocated written blocks.

Dependencies/integration:
- Depends on iomap, bmap, log forcing, VFS layout breaking, pagecache invalidation, and inode transaction machinery.
- Wired in only when block-layout export support is enabled.

Risks:
- Locking is subtle: IOLOCK and inode locks interact with VFS layout callbacks and direct allocation paths.
- Realtime and reflink inodes are rejected because exported semantics/dev identification are insufficient here.
- Server crash safety depends on forcing transactions/log after block allocation.

Study notes:
- There are two phases for writes: map/allocate-and-persist blocks, then later commit written extents and size/timestamps.
- This code is about coherence with remote clients as much as extent mapping.

## `sources/bpf-next/fs/xfs/xfs_pnfs.h`
Purpose: conditional pNFS block-layout API declarations.

Important symbols/configuration:
- Declares `xfs_fs_get_uuid`, `xfs_fs_map_blocks`, `xfs_fs_commit_blocks`, `xfs_break_leased_layouts` under `CONFIG_EXPORTFS_BLOCK_OPS`.
- Provides a no-op inline fallback for `xfs_break_leased_layouts` otherwise.

Dependencies/integration:
- Consumers can call layout-break logic unconditionally and rely on config-time stubbing.

Risks:
- Only `xfs_break_leased_layouts` is stubbed here; other pNFS entrypoints simply vanish when config is off.

Study notes:
- This header is a compile-time feature gate, not a runtime dispatch layer.

## `sources/bpf-next/fs/xfs/xfs_pwork.c`
Purpose: lightweight abstraction for running obviously parallelizable XFS work on a dedicated workqueue.

Important symbols/configuration:
- `xfs_pwork_init` allocates an unbound/freezable/sysfs-visible workqueue and records the callback.
- `xfs_pwork_queue` wraps work item setup and atomic work counting.
- `xfs_pwork_work` invokes the caller callback, latches the first error into `pctl->error`, and wakes pollers when all work finishes.
- `xfs_pwork_poll` waits in 1-second intervals while touching the softlockup watchdog.
- `xfs_pwork_destroy` destroys the workqueue and returns the latched error.

Dependencies/integration:
- Uses standard kernel workqueues, atomics, waitqueues, and tracing.
- Parallelism can be overridden in debug builds via `xfs_globals.pwork_threads`.

Risks:
- Error propagation is “first error wins” and does not cancel queued work automatically; workers must poll `want_abort`.
- `destroy_workqueue` is the synchronization barrier; callers must queue all work before destruction.

Study notes:
- This is coordination scaffolding, not a full task scheduler.
- The polling helper exists specifically for contexts such as mount that may hold locks too long for a single blocking wait.

## `sources/bpf-next/fs/xfs/xfs_pwork.h`
Purpose: public interface for XFS parallel work control.

Important symbols/configuration:
- `struct xfs_pwork_ctl` holds the workqueue, mount pointer, callback, waitqueue, outstanding count, and latched error.
- `struct xfs_pwork` is the per-item embedding hook.
- `xfs_pwork_ctl_want_abort` / `xfs_pwork_want_abort` expose cooperative cancellation via the latched error.
- Declares init/queue/destroy/poll helpers.

Dependencies/integration:
- Clients embed `struct xfs_pwork` inside their own work structs and pass a shared `xfs_pwork_ctl`.

Risks:
- Abort is advisory only; callers must explicitly check `want_abort`.
- `XFS_PWORK_SINGLE_THREADED` just nulls `pctl`; callers must handle that pattern correctly.

Study notes:
- Read this with the `.c` file: the header shows the cooperative-abort contract and embedding model.
