## `sources/bpf-next/fs/xfs/xfs_qm.c`
- Purpose: core XFS quota manager implementation for mount/unmount lifecycle, dquot cache ownership, quota inode setup, quota attach/detach on inodes, quotacheck, and quota-aware vnode helpers.
- Important symbols: `xfs_qm_init_quotainfo`, `xfs_qm_init_quotainos`, `xfs_qm_mount_quotas`, `xfs_qm_unmount`, `xfs_qm_dqattach_locked`, `xfs_qm_dqdetach`, `xfs_qm_quotacheck`, `xfs_qm_qino_alloc`, `xfs_inode_near_dquot_enforcement`. `xfs_qm_dquot_walk` is the generic radix-tree walker used by purge/flush paths.
- Configuration/feature branches: separate handling for metadir quota files (`xfs_has_metadir`), rtgroups vs legacy realtime quota attachment, bigtime expiry conversion, zoned/realtime restrictions during quota mount, and optional online scrub retention of `qi_dirip`.
- Dependencies: uses mount/sb state, dquot cache APIs, radix tree + `list_lru`, shrinker registration, transaction/log helpers, inodegc flushing, metadata-directory helpers, realtime-group helpers, and buffer verifiers/checksums for quota blocks.
- Integration role: this is the central coordinator between on-disk quota inodes, in-memory dquot lifetime, quota syscalls/quotactl, mount-time consistency repair, and regular inode operations such as create/chown/rename/stat accounting.
- Risks: heavy lock choreography (`qi_tree_lock`, `q_lockref`, `q_qlock`, dq flush lock, inode locks) and explicit dead/refcount transitions make reclaim/purge paths easy to get wrong; quotacheck intentionally tolerates partial corruption and resets counters in bulk, so failures can disable quotas and destroy `m_quotainfo`; several paths temporarily unlock/relock inodes or use best-effort flushing.
- Study notes: follow mount flow first (`xfs_qm_mount_quotas` -> `xfs_qm_init_quotainfo` -> optional `xfs_qm_quotacheck`), then dquot cache lifecycle (`walk`/`purge`/shrinker), then operational helpers (`vqalloc`, `chown`, create attach). The comments around quotacheck and COW-like delayed flushing are high signal.

## `sources/bpf-next/fs/xfs/xfs_qm.h`
- Purpose: internal quota-manager declarations and the per-filesystem `xfs_quotainfo` definition.
- Important symbols: `struct xfs_quotainfo`, `struct xfs_def_quota`, `xfs_dquot_tree`, `xfs_quota_inode`, `xfs_get_defquota`, `struct xfs_mod_ino_dqtrx_params`, `struct xfs_dquot_acct`, `XFS_DQITER_MAP_SIZE`, `XFS_IS_DQUOT_UNINITIALIZED`.
- Configuration: time-limit defaults are fixed macros; hook-related parameters are always declared here, while live-hook behavior is gated elsewhere.
- Dependencies: includes dquot/dquot-item headers and exposes transaction-log entry points (`xfs_trans_mod_dquot`, `xfs_trans_dqjoin`, `xfs_trans_log_dquot`) used by quota update paths.
- Integration role: shared ABI between quota core, quota syscalls, transaction accounting, and hook consumers; encapsulates the three per-type radix trees and default-limit state.
- Risks: helpers assume valid `xfs_dqtype_t`; invalid types fall into `ASSERT(0)` and return `NULL`, so misuse is a debug-time catch more than a runtime guard.
- Study notes: `qi_dqchunklen`, `qi_dqperchunk`, expiry bounds, and the hook lists explain what state `xfs_qm.c` computes and why later syscall/reporting code can avoid rereading defaults.

## `sources/bpf-next/fs/xfs/xfs_qm_bhv.c`
- Purpose: quota behavior around mount-time policy decisions and project-quota-aware `statvfs`.
- Important symbols: `xfs_qm_statvfs`, `xfs_fill_statvfs_from_dquot`, `xfs_qm_validate_state_change`, `xfs_qm_newmount`, `xfs_qm_resume_quotaon`.
- Configuration/feature branches: metadir filesystems get quota-state restoration from on-disk flags; read-only or norecovery mounts reject quota state changes; project quota is used to virtualize directory-tree capacity reporting.
- Dependencies: relies on dquot lookup/locking, mount sb flags, quota macros, and generic VFS `kstatfs`.
- Integration role: small policy layer between mount option parsing / mount sequencing and the main quota engine; also adapts project quota semantics into filesystem stats visible to userspace.
- Risks: mount-time logic deliberately zeroes `m_qflags` and defers real initialization when quotacheck is needed; callers must preserve/restore saved flags correctly.
- Study notes: read `xfs_qm_newmount` as the handoff point between superblock quota state and later `xfs_qm_mount_quotas`.

## `sources/bpf-next/fs/xfs/xfs_qm_syscalls.c`
- Purpose: syscall-facing quota operations: enable/disable enforcement, truncate quota files, set/get individual quota limits and iterate dquots.
- Important symbols: `xfs_qm_scall_quotaoff`, `xfs_qm_scall_quotaon`, `xfs_qm_scall_trunc_qfiles`, `xfs_qm_scall_setqlim`, `xfs_qm_scall_getquota`, `xfs_qm_scall_getquota_next`, plus helpers `xfs_setqlim_limits`, `xfs_setqlim_timer`, `xfs_qm_scall_getquota_fill_defaults`, `xfs_qm_scall_getquota_fill_qc`.
- Configuration/policy: accounting cannot actually be turned off anymore; `quotaon` only enables enforcement bits; default limits for missing dquots are surfaced to userspace when configured; timer fields are masked by `XFS_QC_MASK`.
- Dependencies: quota inode loading, transactions, dquot attach/join/logging, superblock sync, inodegc push, and `qc_dqblk` userspace quota structs.
- Integration role: translates syscall-level semantics into the in-core quota manager and on-disk superblock state, including id `0` as the default/root dquot control plane.
- Risks: some state changes are split between on-disk `sb_qflags` and in-core `m_qflags`, especially rootfs-like cases; error handling preserves existing behavior such as `-EEXIST` for already-off/on states.
- Study notes: `setqlim` is the main limit/timer mutation path; `getquota` vs `getquota_next` show the difference between exact lookup and scan/reporting.

## `sources/bpf-next/fs/xfs/xfs_quota.h`
- Purpose: shared quota interface/macros used across XFS, including transactional dquot delta tracking and compile-time stubs when quota support is disabled.
- Important symbols: `XFS_NOT_DQATTACHED`, `XFS_QM_NEED_QUOTACHECK`, `xfs_quota_chkd_flag`, `struct xfs_dqtrx`, `enum xfs_apply_dqtrx_type`, `struct xfs_apply_dqtrx_params`, exported quota/vop APIs, and `xfs_quota_unreserve_blkres`.
- Configuration: `CONFIG_XFS_QUOTA` switches between full declarations and no-op inline stubs; `CONFIG_XFS_LIVE_HOOKS` changes `xfs_trans_mod_ino_dquot` from a macro alias to a real hookable function family.
- Dependencies: transaction layer, dquot types, inode type, and mount/sb state. This file is the include point for most quota-aware code outside the quota manager.
- Integration role: contracts quota behavior into the rest of XFS without forcing callers to know whether quota support or live hooks are compiled in.
- Risks: macro-based stubs mean call sites can compile away quota behavior entirely; studies of behavior must always check config context.
- Study notes: the disabled-config section is useful for understanding which paths are meant to be semantically optional versus structurally mandatory.

## `sources/bpf-next/fs/xfs/xfs_quotaops.c`
- Purpose: XFS implementation of `quotactl_ops`, bridging generic Linux quota control calls to XFS quota-manager syscalls.
- Important symbols: `xfs_fs_get_quota_state`, `xfs_fs_set_info`, `xfs_quota_enable`, `xfs_quota_disable`, `xfs_fs_rm_xquota`, `xfs_fs_get_dqblk`, `xfs_fs_get_nextdqblk`, `xfs_fs_set_dqblk`, `xfs_quotactl_operations`.
- Configuration/policy: maps Linux `FS_QUOTA_*` flags and `USRQUOTA/GRPQUOTA/PRJQUOTA` types to XFS-specific flags/types; `set_info` only accepts timer fields via `XFS_QC_SETINFO_MASK`.
- Dependencies: depends directly on `xfs_qm_scall_*` functions and generic quota core structs (`qc_state`, `qc_info`, `qc_dqblk`, `kqid`).
- Integration role: this is the narrow VFS-facing entry layer; it contains very little policy beyond read-only / quota-enabled checks and type/flag translation.
- Risks: state reporting reads live `m_quotainfo` contents and reloads quota inodes; failures there propagate to userspace even when quotas are otherwise enabled.
- Study notes: use this file to see the public control surface; all substantive behavior is delegated into `xfs_qm_syscalls.c` and `xfs_qm.c`.

## `sources/bpf-next/fs/xfs/xfs_refcount_item.c`
- Purpose: deferred-log intent/done item implementation for refcount btree updates, including runtime logging, deferred execution, and log recovery.
- Important symbols: `xfs_cui_log_item`/`xfs_cud_log_item` lifecycle (`xfs_cui_init`, `xfs_cui_release`, `xfs_refcount_update_create_intent`, `xfs_refcount_update_create_done`), `xfs_refcount_defer_add`, `xfs_refcount_update_finish_item`, `xfs_refcount_recover_work`, and the defer-op descriptors `xfs_refcount_update_defer_type` / `xfs_rtrefcount_update_defer_type`.
- Configuration/feature branches: separate log item types for data vs realtime (`XFS_LI_CUI[_RT]`, `XFS_LI_CUD[_RT]`); `CONFIG_XFS_RT` enables realtime-specific finish/create/recovery, otherwise recovered RT items are treated as corruption.
- Dependencies: transaction/log/AIL infrastructure, deferred-op framework, refcount update executor (`xfs_refcount_finish_one`, `xfs_rtrefcount_finish_one`), recovery helpers, and rtgroup/AG grouping.
- Integration role: this is the journaling contract that makes multi-transaction refcount updates crash-recoverable. Reflink and COW paths ultimately depend on this machinery.
- Risks: correctness depends on dual-reference lifetime rules between committed intent items, done items, and unpin ordering; recovery rejects malformed extents and can escalate to filesystem corruption.
- Study notes: the core flow is create intent -> queue deferred updates -> finish items into btrees -> log done item -> recovery replays unfinished intents. The comments around refcounts and AIL ordering are key.

## `sources/bpf-next/fs/xfs/xfs_refcount_item.h`
- Purpose: declarations and structure layouts for refcount intent/done log items.
- Important symbols: `XFS_CUI_MAX_FAST_EXTENTS`, `struct xfs_cui_log_item`, `xfs_cui_log_item_sizeof`, `struct xfs_cud_log_item`, `xfs_refcount_defer_add`, `xfs_cui_log_space`, `xfs_cud_log_space`.
- Dependencies: expects log-format structs and `struct xfs_log_item` from included XFS headers; consumed by reflink/refcount code and log recovery code.
- Integration role: the header defines the binary/in-core shape of CUI/CUD items and the fast-vs-dynamic allocation threshold.
- Risks: format sizing is part of log ABI; changes here would affect logging and recovery compatibility.
- Study notes: pair with `xfs_refcount_item.c`; the header alone shows the two-item protocol and the “fast extents” cutoff.

## `sources/bpf-next/fs/xfs/xfs_reflink.c`
- Purpose: XFS reflink and CoW engine: shared-extent detection, CoW reservation/allocation/conversion/cancel/remap, recovery cleanup, remap preparation, reflink flag management, and user-visible unshare/remap behavior.
- Important symbols: shared detection (`xfs_reflink_find_shared`, `xfs_reflink_trim_around_shared`, `xfs_bmap_trim_cow`), CoW staging (`xfs_reflink_allocate_cow`, `xfs_reflink_convert_cow[_locked]`, `xfs_reflink_cancel_cow_*`, `xfs_reflink_end_cow`, `xfs_reflink_end_atomic_cow`), remap path (`xfs_reflink_remap_extent`, `xfs_reflink_remap_blocks`, `xfs_reflink_remap_prep`), flag helpers (`xfs_reflink_set_inode_flag`, `xfs_reflink_clear_inode_flag`, `xfs_reflink_unshare`), and recovery (`xfs_reflink_recover_cow`).
- Configuration/feature branches: quota updates are conditional on `CONFIG_XFS_QUOTA`; realtime inode handling is separated through rtgroup/refcount helpers; DAX vs buffered/direct I/O prep paths diverge; software atomic write limit depends on `xfs_can_sw_atomic_write`.
- Dependencies: bmap/bmbt, refcountbt, deferred frees, quota accounting, iomap/DAX, inode/pagecache flush/unmap helpers, AG/rtgroup space reservations, and mount feature flags like reflink/rmapbt/rtgroups.
- Integration role: this is the main glue between shared extent metadata and write/remap semantics. It relies on refcount updates for shared blocks and quota/rmap correctness for block ownership changes.
- Risks: many paths intentionally unlock/relock or roll transactions while mutating mappings; correctness depends on pagecache/writeback/direct-IO exclusion rules documented in comments; partial extents, delalloc, unwritten, and realtime cases are all distinct.
- Study notes: the large opening comment is the best roadmap. Follow lifecycle order: detect shared -> allocate CoW -> write/convert unwritten -> end CoW remap -> clear reflink flag when no shared extents remain.

## `sources/bpf-next/fs/xfs/xfs_reflink.h`
- Purpose: reflink/CoW public header for XFS internals.
- Important symbols: `xfs_can_free_cowblocks`, allocation/remap/cancel/end APIs, shared-extent queries, reflink remap prep helpers, `xfs_reflink_supports_rextsize`, `xfs_reflink_max_atomic_cow`.
- Configuration/policy: `xfs_can_free_cowblocks` encodes the safety rule that dirty pages, writeback, or active direct I/O block COW-fork freeing.
- Dependencies: inode state/pagecache tags and many core reflink functions implemented in `xfs_reflink.c`.
- Integration role: declares the reflink surface consumed by bmap, writeback, remap, growfs-rt, and recovery code.
- Risks: the inline `xfs_can_free_cowblocks` is easy to overlook but central to safe reflink-flag clearing and COW cleanup.
- Study notes: use this file as the feature map before diving into `xfs_reflink.c`.

## `sources/bpf-next/fs/xfs/xfs_rmap_item.c`
- Purpose: deferred-log intent/done item implementation for reverse-mapping btree updates, mirroring the refcount intent model.
- Important symbols: `xfs_rui_init`, `xfs_rui_release`, `xfs_rmap_update_create_intent`, `xfs_rmap_update_create_done`, `xfs_rmap_defer_add`, `xfs_rmap_update_finish_item`, `xfs_rmap_recover_work`, defer-op descriptors `xfs_rmap_update_defer_type` / `xfs_rtrmap_update_defer_type`, and recovery ops `xlog_rui_item_ops`, `xlog_rud_item_ops`.
- Configuration/feature branches: separate RT item types (`XFS_LI_RUI_RT`, `XFS_LI_RUD_RT`) under `CONFIG_XFS_RT`; non-RT builds treat recovered RT items as corruption.
- Dependencies: transaction/log/AIL infrastructure, deferred-op framework, rmap executor (`xfs_rmap_finish_one`), rtgroup/AG grouping, and log recovery helpers.
- Integration role: crash-recoverable journaling layer for rmapbt updates, used by extent mapping/unmapping/conversion/free/alloc operations elsewhere in XFS.
- Risks: encoded `xfs_map_extent.me_flags` are dense and type-sensitive; recovery validates owner, file offset, physical extent, and flags before replay. Lifetime rules mirror CUI/CUD complexity.
- Study notes: compare directly with `xfs_refcount_item.c`; the structure is nearly parallel, but the encoded payload is richer because rmap tracks owner/fork/state/type.

## `sources/bpf-next/fs/xfs/xfs_rmap_item.h`
- Purpose: declarations and in-core shapes for rmap intent/done log items.
- Important symbols: `XFS_RUI_MAX_FAST_EXTENTS`, `struct xfs_rui_log_item`, `xfs_rui_log_item_sizeof`, `struct xfs_rud_log_item`, `xfs_rmap_defer_add`, `xfs_rui_log_space`, `xfs_rud_log_space`.
- Dependencies: consumed by rmap update code and recovery/log infrastructure; relies on log-format definitions elsewhere.
- Integration role: defines the fixed interface for batching rmap operations into journal items and the fast allocation threshold.
- Risks: as with refcount items, structure sizing is log-format sensitive.
- Study notes: the comments are useful for transaction sequencing expectations: first transaction records the intent; later transactions complete rmap/bnobt/cntbt work and log done items.

## `sources/bpf-next/fs/xfs/xfs_rtalloc.c`
- Purpose: realtime-space allocator, realtime growfs, rtgroup mount/unmount helpers, realtime superblock/metadata initialization, and free-extent recounting.
- Important symbols: allocation search/update helpers (`xfs_rtany_summary`, `xfs_rtallocate_range`, `xfs_rtallocate_extent_exact/near/size/block`, `xfs_rtallocate_rtgs`, `xfs_bmap_rtalloc`), growfs helpers (`xfs_growfs_rt`, `xfs_growfs_rtg`, `xfs_growfs_rt_bmblock`, `xfs_growfs_check_rtgeom`), mount helpers (`xfs_rtmount_readsb`, `xfs_rtmount_init`, `xfs_rtmount_inodes`, `xfs_rtunmount_inodes`), and recount helper `xfs_rtalloc_reinit_frextents`.
- Configuration/feature branches: `CONFIG_XFS_RT` governs the whole facility; behavior diverges sharply for rtgroups, zoned filesystems, rmapbt/reflink/quota presence, and optional realtime superblock support.
- Dependencies: RT bitmap/summary metadata, rtgroup abstractions, transactions, inode/block mapping, quota and reflink checks, rtrmap/rtrefcount btrees, zone allocator, mount feature flags, and summary-cache buffering.
- Integration role: owns allocation and expansion of the realtime section and coordinates with reflink/quota feature constraints, metadata inode sizing, and superblock counter updates.
- Risks: growfs is multi-stage and partially committed; on error it may need to roll back rtgroup in-memory geometry and cache state. Allocation code mixes summary-cache heuristics, alignment products, busy-extent flushing, and per-rtgroup locking.
- Study notes: separate two concerns while reading: normal allocation (`xfs_bmap_rtalloc` down to `xfs_rtallocate_*`) vs growth/mount (`xfs_growfs_rt*`, `xfs_rtmount_*`). The comments around bitmap block growth and rtgroup behavior are especially useful.

## `sources/bpf-next/fs/xfs/xfs_rtalloc.h`
- Purpose: public internal header for realtime allocator/growfs/mount APIs and non-RT stubs.
- Important symbols: `xfs_rtmount_readsb`, `xfs_rtmount_init`, `xfs_rtmount_inodes`, `xfs_growfs_rt`, `xfs_rtalloc_reinit_frextents`, `xfs_growfs_check_rtgeom`, `xfs_rtallocate_rtgs`.
- Configuration: `CONFIG_XFS_RT` switches between real declarations and stubbed behavior; non-RT builds return `-ENOSYS` or no-op depending on the call.
- Dependencies: mount/trans types and growfs request struct.
- Integration role: exposes the realtime subsystem to mount, growfs, and block-mapping code while isolating compile-time feature removal.
- Risks: the non-RT macro for `xfs_rtmount_inodes` appears intended as a stub but references `mp` inside the macro body even though the parameter name is `m`; that is a notable visible typo risk in the disabled-config path.
- Study notes: good place to confirm which realtime services are optional and which callers expect graceful stubs.
