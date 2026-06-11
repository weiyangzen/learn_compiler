## `sources/bpf-next/fs/xfs/xfs_trans_ail.c`
- Purpose: implements XFS AIL management, i.e. the ordered in-memory list of committed log items that still pin log tail progress. It handles insertion/removal, cursor-safe traversal, tail-LSN updates, and the `xfsaild` push thread.
- Important symbols: `struct xfs_ail`, cursor helpers (`xfs_trans_ail_cursor_*`), splice/delete helpers (`xfs_ail_splice`, `xfs_ail_delete`), push path (`xfsaild_push_item`, `xfsaild_process_logitem`, `xfsaild_push`), daemon main loop `xfsaild`, bulk update API `xfs_trans_ail_update_bulk`, delete API `xfs_trans_ail_delete`.
- Dependencies/config: heavy use of list APIs, spinlocks, waitqueues, kthreads, XFS LSN comparison/macros, log item ops (`iop_push`), delayed-write buffer submission, tracepoints, stats, and shutdown/error-tag injection. `DEBUG` enables sorted-order validation via `xfs_ail_check`.
- Integration role: central bridge between transaction commit/relog activity and log-space reclamation. AIL min/max LSN feeds log tail accounting; `xfsaild` pushes dirty metadata/buffers so log space can be freed; bulk update path is the main transaction-side insertion/reposition mechanism.
- Risks: cursor invalidation uses tagged pointers (`low bit == invalid`), so misuse would be subtle; push callbacks may drop/reacquire `ail_lock`, making post-push dereferences unsafe; deletion/update correctness directly affects tail-LSN and log-space wakeups; daemon backoff thresholds (`100`, `1000`, `90%`) are heuristic and latency-sensitive.
- Study notes: follow `xfs_trans_ail_update_bulk` -> `xfs_ail_update_finish` for commit-side flow, and `xfsaild_push` -> `xfsaild_process_logitem` for reclaim flow. Tail-space accounting is concentrated in `__xfs_ail_assign_tail_lsn`.

## `sources/bpf-next/fs/xfs/xfs_trans_buf.c`
- Purpose: transaction-facing buffer attachment and state management for XFS metadata buffers.
- Important symbols: buffer lookup `xfs_trans_buf_item_match`, join helpers `_xfs_trans_bjoin` / `xfs_trans_bjoin`, acquisition APIs `xfs_trans_get_buf_map`, `xfs_trans_read_buf_map`, release/detach `xfs_trans_brelse`, `xfs_trans_bdetach`, state setters `xfs_trans_dirty_buf`, `xfs_trans_log_buf`, `xfs_trans_binval`, `xfs_trans_ordered_buf`, and buffer-type tagging helpers.
- Dependencies/config: depends on `struct xfs_buf`, `struct xfs_buf_log_item`, transaction item list `tp->t_items`, buffer cache/read APIs, log-item flags, and iodone handlers such as `xfs_buf_inode_iodone` / `xfs_buf_dquot_iodone`.
- Integration role: this is the transaction wrapper around raw buffers. It ensures a buffer has a log item, ties reference/lifetime to the transaction, tracks recursive acquisition, and records logging semantics needed by commit, AIL insertion, recovery, and iodone cleanup.
- Risks: recursion handling (`bli_recur`) and refcount assumptions are correctness-critical; releasing a non-dirty/non-stale buffer detaches it immediately, which differs from dirty/stale cases; stale/invalidation path rewrites multiple flags and zeroes logged region maps, so ordering bugs would impact replay safety.
- Study notes: compare `xfs_trans_dirty_buf`, `xfs_trans_log_buf`, `xfs_trans_binval`, and `xfs_trans_ordered_buf`; they all mark transaction dirtiness but mean different recovery/writeback behavior.

## `sources/bpf-next/fs/xfs/xfs_trans_dquot.c`
- Purpose: transaction-time quota accounting, reservation, delta application, and optional live-hook notifications for dquot updates.
- Important symbols: join/log helpers `xfs_trans_dqjoin`, `xfs_trans_log_dquot`; per-transaction quota bookkeeping `xfs_trans_mod_dquot`, `xfs_trans_dup_dqinfo`, `xfs_trans_apply_dquot_deltas`, `xfs_trans_unreserve_and_mod_dquots`; reservation APIs `xfs_trans_reserve_quota_bydquots`, `xfs_trans_reserve_quota_nblks`, `xfs_trans_reserve_quota_icreate`; hook support under `CONFIG_XFS_LIVE_HOOKS`.
- Dependencies/config: depends on dquot structures/locks, `tp->t_dqinfo`, quota enablement macros, health/shutdown paths, warning delivery via `quota_send_warning`, and optional hook infrastructure.
- Integration role: records quota deltas inside a transaction, applies them atomically at commit, or unwinds reservations on abort. It also bridges inode activity to user/group/project quotas through `xfs_trans_mod_dquot_byino`.
- Risks: reservation math is intentionally subtle, especially `xfs_apply_quota_reservation_deltas`; abort path only unreserves and discards deltas, so callers must not expect partial application; lock ordering over multiple dquots matters and is centralized in `xfs_trans_dqlockedjoin`.
- Study notes: the quota model distinguishes reservation fields from usage delta fields. The code separately tracks regular blocks, realtime blocks, and inodes, plus “delayed allocation” deltas.

## `sources/bpf-next/fs/xfs/xfs_trans_priv.h`
- Purpose: private transaction/AIL declarations shared within XFS transaction internals.
- Important symbols: `struct xfs_ail_cursor`, `struct xfs_ail`, inline helpers `xfs_ail_min`, `xfs_trans_ail_update`, `xfs_ail_push`, `xfs_ail_push_all`, `xfs_ail_get_push_target`, `xfs_ail_assign_tail_lsn`, `xfs_trans_ail_copy_lsn`.
- Dependencies/config: relies on list heads, spinlocks, waitqueues, kthread state, and `xfs_lsn_t`; `BITS_PER_LONG` gates whether LSN copying needs locking on 32-bit.
- Integration role: defines the shared AIL state layout and exposes the core insertion/deletion/traversal hooks used by transaction commit, shutdown, and push-daemon code.
- Risks: the cursor comment documents the tagged-pointer invalidation scheme; anyone touching cursor semantics must preserve lock-held traversal guarantees. `__releases(ailp->ail_lock)` annotations are important for call-chain reasoning.
- Study notes: this header is the map for understanding `xfs_trans_ail.c`; most interesting behavior is implemented there.

## `sources/bpf-next/fs/xfs/xfs_verify_media.c`
- Purpose: ioctl backend to verify raw media by issuing reads across a requested device range and optionally reporting data loss through healthmon/fsnotify-style paths.
- Important symbols: `xfs_verify_media`, `xfs_verify_media_error`, `xfs_verify_report_losses`, `xfs_verify_report_data_lost`, `xfs_verify_iosize`, `xfs_verify_alloc_folio`, public entry `xfs_ioc_verify_media`.
- Dependencies/config: depends on `struct xfs_verify_media` UAPI, BIO/folio/block-layer APIs, health monitoring, reverse-mapping btrees, transaction allocation for rmap walks, and `fserror_report_data_lost`. Works across data/log/rt devices.
- Integration role: operational tooling path, not normal metadata update path. It converts raw media verification failures into XFS-specific health reports and, when rmap exists, identifies impacted files or marks metadata owners sick.
- Risks: error handling intentionally treats some BIO statuses as data-loss indicators and ignores others as transient; range alignment and end-of-device clamping are strict; loss reporting only covers rmap-capable filesystems and depends on best-effort inode lookups.
- Study notes: note the three ranges tracked in `xfs_verify_media` comments. The code updates `me_start_daddr` progressively so callers can resume long scans.

## `sources/bpf-next/fs/xfs/xfs_verify_media.h`
- Purpose: minimal internal declaration surface for the media-verification ioctl handler.
- Important symbols: forward declaration of `struct xfs_verify_media`; prototype `xfs_ioc_verify_media`.
- Dependencies/config: tied to `struct file` and the userspace-visible `xfs_verify_media` layout defined elsewhere.
- Integration role: allows other XFS code to call the ioctl implementation without exposing implementation details.
- Risks: none beyond ABI coupling to the external UAPI struct.
- Study notes: this header is intentionally narrow; the real behavior is all in `xfs_verify_media.c`.

## `sources/bpf-next/fs/xfs/xfs_xattr.c`
- Purpose: VFS xattr glue for XFS, including get/set/list operations and optional logged-xattr feature enablement.
- Important symbols: `xfs_attr_change`, `xfs_xattr_get`, `xfs_xattr_set`, `xfs_xattr_flags_to_op`, handler table `xfs_xattr_handlers`, list helpers `xfs_xattr_put_listent` / `__xfs_xattr_put_listent`, `xfs_vn_listxattr`, plus logged-xattr helpers `xfs_attr_grab_log_assist` / `xfs_attr_want_log_assist`.
- Dependencies/config: depends on xattr namespaces, `xfs_attr_*` libxfs logic, ACL integration, quota attachment, mount feature bits, and debug-only `xfs_globals.larp` path for enabling logged xattrs.
- Integration role: translates VFS xattr operations into XFS attribute transactions, sets DA args, enables special reserve-pool behavior for trusted/system/security/ACL namespaces, and filters private namespaces from listing.
- Risks: logged-xattr enablement mutates log incompat features and is guarded by filesystem capability checks; list output size accounting is manual and uses `context->count = -1` to signal `-ERANGE`; trusted namespace visibility is CAP_SYS_ADMIN-gated.
- Study notes: `xfs_attr_change` is the main policy wrapper; actual on-disk mutation is delegated to `xfs_attr_set`. ACL names are remapped during listing to system xattr names.

## `sources/bpf-next/fs/xfs/xfs_xattr.h`
- Purpose: small interface header for XFS xattr support.
- Important symbols: `xfs_attr_change`, `xfs_xattr_handlers`.
- Dependencies/config: depends on forward-declared `enum xfs_attr_update` and `struct xfs_da_args`, plus VFS xattr handler infrastructure.
- Integration role: exposes the transaction-aware xattr change helper and the handler array used when wiring inode operations.
- Risks: minimal; behavior is in the `.c` file.
- Study notes: useful as the top-level xattr entrypoints index.

## `sources/bpf-next/fs/xfs/xfs_zone_alloc.c`
- Purpose: core zoned realtime-space placement engine for XFS, including open-zone lifecycle, zone selection, write submission, mount-time zone discovery, and accounting of reclaimable/free space.
- Important symbols: `struct xfs_open_zone` ref handling, reclaim bucket helpers, `xfs_open_zone`, `xfs_select_zone*`, `xfs_zone_alloc_blocks`, `xfs_zone_alloc_and_submit`, `xfs_zoned_end_io`, `xfs_zone_free_blocks`, mount/unmount paths `xfs_mount_zones` / `xfs_unmount_zones`.
- Dependencies/config: depends on RT groups, rmap inode accounting, iomap ioends, freecounter accounting, GC thread wakeups, block-zone queries, and zone-private structures in `xfs_zone_priv.h`.
- Integration role: sits between buffered/direct writeback machinery and zoned RT allocation policy. It chooses where data lands, preserves sequential-write rules, updates rmap “used blocks”, and initializes the entire zoned allocator view at mount.
- Risks: concurrency is split across multiple domains (`zi_open_zones_lock`, `oz_alloc_lock`, rmap inode ILOCK, RCU on cached zones); mount-time reconstruction of write pointers on conventional zones is heuristic; racing data writes vs GC remap are handled best-effort by `old_startblock` checks.
- Study notes: read in three passes: zone state/accounting, runtime selection/allocation, mount-time reconstruction. `xfs_zoned_pack_tight` and hint scoring define placement heuristics.

## `sources/bpf-next/fs/xfs/xfs_zone_alloc.h`
- Purpose: exported zoned-allocation API for other XFS components.
- Important symbols: `struct xfs_zone_alloc_ctx`, reservation flags `XFS_ZR_GREEDY`, `XFS_ZR_NOWAIT`, `XFS_ZR_RESERVED`, prototypes for reservation, submission, free, end-io, stats, and mount/GC lifecycle.
- Dependencies/config: `CONFIG_XFS_RT` gates real implementations of mount/GC helpers; otherwise stubs return `-EIO` or no-op.
- Integration role: separates generic callers from the zoned allocator implementation details and provides a stable call surface.
- Risks: caller must pair reserve/unreserve and manage `open_zone` ownership through the context correctly.
- Study notes: this header is the best short inventory of zoned-RT entrypoints.

## `sources/bpf-next/fs/xfs/xfs_zone_gc.c`
- Purpose: garbage collector for zoned XFS realtime groups, moving live data out of partially used zones and resetting emptied zones.
- Important symbols: GC state structs `xfs_zone_gc_data`, `xfs_gc_bio`, `xfs_zone_gc_iter`; victim selection `xfs_zone_gc_select_victim`; target zone handling `xfs_zone_gc_select_target`; chunk pipeline `xfs_zone_gc_start_chunk`, `xfs_zone_gc_write_chunk`, `xfs_zone_gc_finish_chunk`; reset flow `xfs_zone_gc_reset_sync`, `xfs_zone_gc_reset_zones`; thread main `xfs_zoned_gcd`.
- Dependencies/config: depends on RT rmap queries, scratch folios, biosets, reserved free-space pools, zone reset/discard ops, inode layout breakage, and zoned allocator accounting/wakeup helpers.
- Integration role: background reclamation engine that makes sequential-zone allocation sustainable. It cooperates with `xfs_zone_alloc.c` via reclaim buckets, reserved GC target zones, and reset queues.
- Risks: correctness depends on speculative-copy/remap ordering; chunk remap must tolerate concurrent user writes and relies on later mapping validation; GC intentionally does not support reflinked data; target-zone reserved-space accounting is manually adjusted under `m_sb_lock`.
- Study notes: the pipeline is read victim extent -> buffer in scratch ring -> write to target zone -> on completion remap inode -> eventually reset victim zone. Comments explain deadlock avoidance and why GC reserves its own space.

## `sources/bpf-next/fs/xfs/xfs_zone_info.c`
- Purpose: seq_file reporting for zoned XFS internal state.
- Important symbols: `xfs_zoned_show_stats`, `xfs_show_open_zone`, `xfs_show_full_zone_used_distribution`, write-hint string helpers.
- Dependencies/config: depends on `struct xfs_zone_info`, open-zone list, freecounter helpers, and `xfs_zoned_need_gc`.
- Integration role: observability/debug surface for runtime zoned allocator and GC state.
- Risks: stats are lock-snapshots, not globally atomic; bucket distribution only covers “fully written but reclaimable” zones plus a derived full count.
- Study notes: good quick entrypoint to understand allocator state variables and what operators can inspect.

## `sources/bpf-next/fs/xfs/xfs_zone_priv.h`
- Purpose: private zoned-XFS data structures and internal helper prototypes.
- Important symbols: `struct xfs_open_zone`, `struct xfs_zone_info`, bucket count `XFS_ZONE_USED_BUCKETS`, internal APIs for open-zone creation, GC mount/reset, reclaimability checks, and reservation wakeups.
- Dependencies/config: depends on RT groups, RCU, list heads, waitqueues, and task structs.
- Integration role: shared private contract between zoned allocator, GC, and reservation code.
- Risks: field comments define lock ownership precisely; violating them would be easy and dangerous because the same zone state is observed under spinlock, inode ILOCK, and RCU.
- Study notes: read this before `xfs_zone_alloc.c` or `xfs_zone_gc.c`; it captures the concurrency model.

## `sources/bpf-next/fs/xfs/xfs_zone_space_resv.c`
- Purpose: reserved-space accounting and waiter management for zoned realtime allocations.
- Important symbols: `xfs_zoned_default_resblks`, `xfs_zoned_space_reserve`, `xfs_zoned_space_unreserve`, `xfs_zoned_add_available`, waiter queue struct `xfs_zone_reservation`, internal helpers `xfs_zoned_reserve_available` and greedy fallback `xfs_zoned_reserve_extents_greedy`.
- Dependencies/config: depends on freecounter APIs, inodegc flushing, GC-thread wakeups, and `zi_reclaim_reservations` ordering.
- Integration role: separates “total free RT extents” from “instantly writable RT extents”, ensuring user writers, GC, and reserved pools do not deadlock each other.
- Risks: two counters (`XC_FREE_RTEXTENTS` vs `XC_FREE_RTAVAILABLE`) must stay consistent; waiter ordering is FIFO-like via list traversal; `XFS_ZR_RESERVED` bypasses wait-list fairness by design.
- Study notes: this file explains the allocator’s two-space model better than comments elsewhere.

## `sources/bpf-next/fs/zonefs/Kconfig`
- Purpose: build-time enablement for the `zonefs` filesystem.
- Important symbols/configuration: `config ZONEFS_FS`, `depends on BLOCK`, `depends on BLK_DEV_ZONED`, `select FS_IOMAP`, `select CRC32`.
- Dependencies/config: requires zoned block-device support and iomap infrastructure; CRC32 is needed for on-disk superblock checksum validation.
- Integration role: exposes zonefs as a tristate module/subsystem.
- Risks: none in code terms; dependency selection indicates hard reliance on zoned block semantics.
- Study notes: the minimal dependency set explains why zonefs code is iomap-centric and block-device focused.

## `sources/bpf-next/fs/zonefs/Makefile`
- Purpose: build recipe for the zonefs module.
- Important symbols/configuration: `obj-$(CONFIG_ZONEFS_FS) += zonefs.o`; aggregate object parts `super.o file.o sysfs.o`; local include path via `ccflags-y += -I$(src)`.
- Dependencies/config: ties compilation directly to `CONFIG_ZONEFS_FS`.
- Integration role: defines the module composition and local header visibility.
- Risks: minimal; note there are only three compiled source units in this subset.
- Study notes: useful when mapping source files to the final module image.

## `sources/bpf-next/fs/zonefs/file.c`
- Purpose: file I/O path for zonefs, including iomap mapping, buffered/direct IO, truncate-as-zone-management, mmap rules, fsync, splice, and explicit-open accounting.
- Important symbols: iomap ops (`zonefs_read_iomap_begin`, `zonefs_write_iomap_begin`), AOPS `zonefs_file_aops`, write paths `zonefs_file_dio_write` / `zonefs_file_buffered_write`, read path `zonefs_file_read_iter`, truncate `zonefs_file_truncate`, open/close accounting `zonefs_seq_file_write_open` / `_close`, file ops table `zonefs_file_operations`.
- Dependencies/config: depends on iomap, zone state from `zonefs.h`, block-zone management ops, writeback, direct-IO completion callbacks, and explicit-open mount option behavior.
- Integration role: enforces zonefs semantics at VFS boundary: sequential-zone files require append-style aligned direct writes; conventional-zone files allow normal buffered/mmap writeback; truncate maps to zone reset/finish.
- Risks: sequential write ordering assumptions explicitly rely on block-layer zoned scheduling; `z_wpoffset` is advanced before IO completion and corrected only on error recovery; explicit-open close failures can force read-only remount to avoid exhausting device zone resources.
- Study notes: key split is conventional vs sequential zone handling. `zonefs_write_checks` and `zonefs_file_dio_write` are the main policy checkpoints.

## `sources/bpf-next/fs/zonefs/super.c`
- Purpose: zonefs superblock handling, mount option parsing, on-disk super validation, zone discovery/grouping, inode creation, directory lookup/readdir, error recovery, and filesystem registration.
- Important symbols: zone state helpers `zonefs_account_active`, `zonefs_zone_mgmt`, `zonefs_handle_io_error`, inode/super ops, zone-group init `zonefs_init_zgroups`, super read `zonefs_read_super`, mount path `zonefs_fill_super`, fs-context ops and module init/exit.
- Dependencies/config: depends on zoned block APIs, crc32, fs_context parsing, inode cache, sysfs registration, and the `zonefs_super` on-disk ABI in `zonefs.h`.
- Integration role: creates the zonefs namespace model where each zone or aggregated conventional-zone range becomes a file under `cnv/` or `seq/`. It also centralizes runtime repair/remount behavior for IO/zone-condition anomalies.
- Risks: zone grouping for aggregated conventional zones rewrites `zone->len/capacity` during scan; read-only/offline handling mutates inode mode and can shrink visible file size; some mount-option names and flag comments are easy to confuse (`errors=...` modes are packed into bitmask semantics).
- Study notes: follow mount flow as `zonefs_read_super` -> `zonefs_init_zgroups` -> root/zgroup inode creation. `__zonefs_io_error` is the runtime recovery hub.

## `sources/bpf-next/fs/zonefs/sysfs.c`
- Purpose: per-mount sysfs exposure of zonefs runtime counters.
- Important symbols: custom attr wrapper `struct zonefs_sysfs_attr`, read-only attributes `max_wro_seq_files`, `nr_wro_seq_files`, `max_active_seq_files`, `nr_active_seq_files`, registration helpers `zonefs_sysfs_register` / `_unregister`, global root init/exit.
- Dependencies/config: depends on kobject/sysfs APIs and `struct zonefs_sb_info`.
- Integration role: publishes open/active sequential-zone limits and current counts under a `zonefs` sysfs hierarchy for mounted instances.
- Risks: registration teardown uses completion + custom release callback; callers must unregister before freeing `sbi`.
- Study notes: matches counters maintained in `super.c` and `file.c`.

## `sources/bpf-next/fs/zonefs/trace.h`
- Purpose: tracepoint definitions for zonefs operations.
- Important symbols: `TRACE_EVENT` definitions for `zonefs_zone_mgmt`, `zonefs_file_dio_append`, `zonefs_iomap_begin`.
- Dependencies/config: depends on tracepoint infrastructure, block op stringification, and `zonefs.h`.
- Integration role: provides lightweight runtime observability for zone management, direct append completions, and iomap translations.
- Risks: trace data includes inode number, sector, size, and offsets; useful for debugging sequencing issues but not synchronized with higher-level state transitions.
- Study notes: the events line up with core operational choke points in `super.c` and `file.c`.

## `sources/bpf-next/fs/zonefs/zonefs.h`
- Purpose: primary internal header for zonefs types, on-disk superblock layout, flags, mount options, and exported helpers.
- Important symbols: `struct zonefs_zone`, `struct zonefs_zone_group`, `struct zonefs_inode_info`, `struct zonefs_super`, feature bits `ZONEFS_F_*`, mount flags `ZONEFS_MNTOPT_*`, `struct zonefs_sb_info`, inline helpers for inode/zone type tests, and public function declarations.
- Dependencies/config: depends on VFS core types, uuid, mutex/kobject infrastructure, and zoned block enums.
- Integration role: defines both the in-memory object model and the on-disk superblock ABI for zonefs.
- Risks: comments around mount-option meanings show naming/comment drift (`ERRORS_RO/ZRO/ZOL/REPAIR` comments are easy to misread); `ZONEFS_ZONE_CNV` uses high bit tagging in `z_flags`; `s_reserved[3988]` size is ABI-sensitive and checked in module init.
- Study notes: this header is sufficient to understand most zonefs state machines before reading implementation files.

## `sources/bpf-next/include/Kbuild`
- Purpose: build-system fragment for header self-tests.
- Important symbols/configuration: `obj-$(CONFIG_DRM_HEADER_TEST) += drm/`.
- Dependencies/config: only affects builds with DRM header tests enabled.
- Integration role: unrelated to XFS/zonefs runtime; indicates this include subtree participates in Kbuild-driven header test compilation.
- Risks: none visible here.
- Study notes: included in the manifest but not functionally connected to the filesystem code above.
