## `sources/bpf-next/fs/xfs/xfs_inode_item_recover.c`
- Purpose: log-recovery code for inode items during XFS replay. `xlog_inode_item_ops` wires inode-specific readahead and commit handlers into generic log recovery.
- Important symbols: `xlog_recover_inode_ra_pass2` issues inode-buffer readahead from either native or 32-bit log formats; `xlog_recover_inode_commit_pass2` is the main replay path; `xfs_log_dinode_to_disk*` converts log-format dinodes to on-disk dinodes, including `bigtime` and 64-bit extent count handling.
- Integration/dependencies: uses buffer I/O and delayed writeback (`xfs_buf_read`, `xfs_buf_delwri_queue`), dinode verification/CRC, BMBT and realtime metadata root conversion, and replay-time cancellation checks. It also depends on inode-item format conversion for legacy log records.
- Risks: replay must not trust logged dinode LSNs, so it writes `current_lsn`; it skips replay if the on-disk v3 inode LSN is newer. The owner-change path reconstructs an inode manually because recovery cannot safely use `xfs_iget` or run transactions. Corruption checks around mode/format, fork offsets, extent counts, and post-recovery verification are critical.
- Study notes: `xfs_recover_inode_owner_change` exists specifically for swapext-style owner reparenting on CRC filesystems, and operates from a recovered `xfs_dinode` plus a recovery buffer list instead of a transaction.

## `sources/bpf-next/fs/xfs/xfs_ioctl.c`
- Purpose: main XFS ioctl implementation and dispatcher for filesystem geometry, bulk inode enumeration, file attributes, mapping queries, growfs, health/scrub, handle-based operations, and maintenance controls.
- Important symbols: `xfs_ioc_fsbulkstat`, `xfs_ioc_bulkstat`, and `xfs_ioc_inumbers` front bulk inode APIs; `xfs_bulk_ireq_setup/teardown` validate v5 bulk requests; `xfs_fileattr_get` and `xfs_fileattr_set` implement xflags/project/extsize/cowextsize changes; `xfs_file_ioctl` dispatches commands.
- Integration/dependencies: ties VFS ioctl entrypoints to bulkstat/inumbers walkers, scrub/health modules, fsmap, exchange-range, DAX/xflag state, quota, reserve-block accounting, label/superblock update logic, and realtime/zoned geometry helpers.
- Risks: this file is ABI-heavy and usercopy-heavy; many paths are privilege-gated and must distinguish shutdown/read-only/write-allowed states correctly. Attribute-setting mixes quota allocation, DAX cache invalidation preparation, and transactional inode updates. Bulk iteration semantics depend on precise `lastino` cursor handling.
- Study notes: there are two bulkstat generations here. The older `xfs_fsop_bulkreq` API uses legacy `xfs_bstat`/`xfs_inogrp` formatters, while the v5 API uses `struct xfs_bulk_ireq` plus flags like `XFS_BULK_IREQ_NREXT64` and `XFS_BULK_IREQ_METADIR`.

## `sources/bpf-next/fs/xfs/xfs_ioctl.h`
- Purpose: local interface header for XFS ioctl support.
- Important symbols: prototypes for `xfs_ioc_swapext`, `xfs_fileattr_get`, `xfs_fileattr_set`, `xfs_file_ioctl`, `xfs_file_compat_ioctl`, and the legacy bulk formatter helpers.
- Integration/dependencies: shared by VFS-facing inode/file code and the compat ioctl layer so they can call into the same ioctl and formatter implementations.
- Risks: small header, but it defines the local linkage surface for user-visible ioctl behavior.
- Study notes: formatter helpers are exported here because compat code reuses them when native output layout is required.

## `sources/bpf-next/fs/xfs/xfs_ioctl32.c`
- Purpose: 32-bit compatibility translation layer for XFS ioctls on kernels with differing userspace/kernel ABI layouts.
- Important symbols: `xfs_compat_ioc_fsbulkstat` mirrors legacy bulkstat semantics with compat pointers; `xfs_fsbulkstat_one_fmt_compat` and `xfs_fsinumbers_fmt_compat` emit compat layouts; `xfs_compat_handlereq_copyin` and compat attrlist/attrmulti helpers translate handle-based interfaces; `xfs_file_compat_ioctl` dispatches compat commands.
- Integration/dependencies: bridges `xfs_ioctl32.h` packed structs to native XFS helpers, with special handling for `CONFIG_X86_X32_ABI` where pointer sizes are compat but data layouts are native.
- Risks: ABI correctness is the whole point here. Copyin/copyout field order, packing, and pointer translation must exactly match historical userspace expectations. The code duplicates some native bulkstat logic, so semantic drift is a maintenance risk.
- Study notes: `BROKEN_X86_ALIGNMENT` gates extra translation for x86_64 alignment/padding mismatches. `xfs_ioctl32_bstat_copyin` is particularly ABI-sensitive and worth close auditing.

## `sources/bpf-next/fs/xfs/xfs_ioctl32.h`
- Purpose: packed compat ABI definitions and ioctl numbers for 32-bit XFS ioctl support.
- Important symbols: compat structs for `xfs_bstat`, `xfs_fsop_bulkreq`, handle requests, `swapext`, attrlist/attrmulti requests, `xfs_inogrp`, and some growfs/fsgeometry variants; compat ioctl numbers such as `XFS_IOC_FSBULKSTAT_32` and `XFS_IOC_SWAPEXT_32`.
- Integration/dependencies: consumed by `xfs_ioctl32.c` to translate 32-bit userspace requests into native kernel structs.
- Risks: every field offset is ABI. `__compat_packed` and the `BROKEN_X86_ALIGNMENT` split preserve historical layout on x86_64.
- Study notes: this header is effectively a binary contract layer; even seemingly redundant fields and packed padding are intentional.

## `sources/bpf-next/fs/xfs/xfs_iomap.c`
- Purpose: XFS-to-iomap translation and allocation engine for reads, buffered writes, direct I/O, DAX, reflink/COW, zeroing, truncate-page handling, zoned realtime writes, and atomic-write support.
- Important symbols: `xfs_iomap_inode_sequence` and `xfs_iomap_valid` implement extent-sequence cookies for stale map invalidation; `xfs_bmbt_to_iomap` converts XFS extent records to `struct iomap`; `xfs_direct_write_iomap_begin`, `xfs_buffered_write_iomap_begin`, `xfs_read_iomap_begin`, `xfs_seek_iomap_begin`, and `xfs_xattr_iomap_begin` are the major iomap entrypoints.
- Integration/dependencies: deeply tied to bmap/extent trees, quota, reflink/COW, DAX, zoned allocation, RT groups, inode log items, and iomap core APIs. It also exports `xfs_zero_range` and `xfs_truncate_page`, which higher-level setattr code uses.
- Risks: this file is lock- and state-heavy. It drops and reacquires inode locks around allocation/conversion, reserves delayed allocation and quota state manually, and must preserve correctness across NOWAIT, OVERWRITE_ONLY, DAX, and reflink cases. The corruption checks for invalid startblock/block-zero access are important because they mark forks sick.
- Study notes: delayed allocation handling is split between sizing/throttling (`xfs_iomap_prealloc_size`, quota/free-space throttles) and insertion/merge logic (`xfs_bmap_add_extent_hole_delay`, `xfs_bmapi_reserve_delalloc`). Atomic writes have two distinct models: hardware single-extent atomic BIOs and software COW-based atomicity.

## `sources/bpf-next/fs/xfs/xfs_iomap.h`
- Purpose: public declarations for XFS iomap helpers and ops tables.
- Important symbols: prototypes for `xfs_iomap_write_direct`, `xfs_iomap_write_unwritten`, `xfs_iomap_eof_align_last_fsb`, `xfs_iomap_inode_sequence`, `xfs_bmbt_to_iomap`, `xfs_zero_range`, and `xfs_truncate_page`; exported iomap ops tables for buffered/direct/read/seek/xattr/DAX/zoned/atomic paths.
- Integration/dependencies: consumed by file and inode code that needs iomap entrypoints or truncate/zero helpers.
- Risks: `xfs_aligned_fsb_count` affects reservation sizing and therefore quota/free-space accounting behavior.
- Study notes: the header exposes the high-level write-path variants clearly; the complexity lives in `xfs_iomap.c`.

## `sources/bpf-next/fs/xfs/xfs_iops.c`
- Purpose: VFS inode-operations implementation for XFS, including create/lookup/link/unlink/symlink/rename, getattr/setattr, ACL/security xattr setup, tmpfile, fiemap, lazytime updates, and inode/i_ops initialization.
- Important symbols: `xfs_generic_create` is the main creation path; `xfs_vn_getattr` reports XFS-specific statx data including DIO alignment and atomic-write capabilities; `xfs_setattr_nonsize` and `xfs_vn_setattr_size` split non-size vs size-changing updates; `xfs_setup_inode`, `xfs_setup_iops`, and `xfs_diflags_to_iflags` initialize VFS-visible inode state.
- Integration/dependencies: integrates ACL/security hooks, iomap zero/truncate/fiemap support, quota/chown flows, xattr/fileattr support, XFS file/dir/symlink ops tables, and DAX/realtime device behavior.
- Risks: creation error unwinding is subtle because ACL/security initialization can fail after inode allocation. Size changes zero/truncate pagecache outside the transaction, then log `i_disk_size` before freeing extents to avoid stale-data exposure after crash. DAX enablement is intentionally one-way at inode setup time.
- Study notes: `xfs_create_need_xattr` is a performance/transaction-shaping heuristic that tries to create an attr fork early if ACL or LSM xattrs are likely. Metadata inodes are marked private in `xfs_setup_inode` so VFS/LSM layers do not treat them like normal files.

## `sources/bpf-next/fs/xfs/xfs_iops.h`
- Purpose: declarations for inode-operation support shared across XFS.
- Important symbols: `xfs_vn_setattr_size`, `xfs_inode_init_security`, `xfs_setup_inode`, `xfs_setup_iops`, `xfs_diflags_to_iflags`, and atomic-write stat helper prototypes.
- Integration/dependencies: included by code that needs VFS inode setup or stat-reporting helpers.
- Risks: small surface, but changes here ripple into inode initialization and statx behavior.
- Study notes: this header exposes the boundary between VFS-facing inode logic and lower XFS internals.

## `sources/bpf-next/fs/xfs/xfs_itable.c`
- Purpose: bulk inode enumeration backend for `bulkstat` and `inumbers` ioctls.
- Important symbols: `xfs_bulkstat_one_int` fetches and formats one inode; `xfs_bulkstat_one` and `xfs_bulkstat` wrap it for single/batch scans; `xfs_inumbers` and `xfs_inumbers_walk` export inode allocation-chunk summaries; `xfs_bulkstat_to_bstat` and `xfs_inumbers_to_inogrp` translate v5 data to legacy ABI.
- Integration/dependencies: built on `xfs_iwalk` and `xfs_inobt_walk`, with empty transactions used so recursive buffer locking can catch btree cycles safely during iteration.
- Risks: cursor progression is user-visible ABI. The code advances `startino` even when skipping private/internal/missing inodes, but preserves the cursor on unexpected errors so userspace can retry and see the same fault. Idmapped mounts are explicitly rejected.
- Study notes: `want_metadir_file` plus the `XFS_IBULK_METADIR` flag exposes only minimal metadata-directory information for scrub-related tooling instead of full inode details.

## `sources/bpf-next/fs/xfs/xfs_itable.h`
- Purpose: shared in-memory request model and callback types for bulk inode enumeration.
- Important symbols: `struct xfs_ibulk` carries mount, idmap, user buffer, cursor, counts, and walk flags; `XFS_IBULK_NREXT64` and `XFS_IBULK_METADIR` control output behavior; `xfs_ibulk_advance` updates buffer pointers and uses `-ECANCELED` as a full-buffer sentinel.
- Integration/dependencies: common contract between ioctl frontends, compat formatting code, and the walkers in `xfs_itable.c`.
- Risks: `-ECANCELED` is overloaded intentionally as “buffer full”, so callers must treat it specially.
- Study notes: this header explains why bulkstat/inumbers formatters are callback-based instead of returning arrays directly.

## `sources/bpf-next/fs/xfs/xfs_iunlink_item.c`
- Purpose: transaction log item for ordered updates to on-disk unlinked-inode pointers (`di_next_unlinked`).
- Important symbols: `xfs_iunlink_log_inode` creates and attaches the item; `xfs_iunlink_item_precommit` performs the actual dinode-buffer update during precommit; `xfs_iunlink_log_dinode` validates the old pointer, writes the new one, recalculates CRC, and logs only the affected field range.
- Integration/dependencies: hooks into transaction item infrastructure, per-ag reference management, inode-buffer mapping, and dinode CRC verification.
- Risks: list integrity depends on `old_agino` matching the on-disk field exactly; mismatch is treated as corruption. The code avoids relogging stale inode-cluster buffers so inode-freeing transactions do not accidentally clear stale state.
- Study notes: this is a deferred-ordering mechanism, not a general inode log item. It exists so inode-cluster buffer logging happens at the right transaction phase.

## `sources/bpf-next/fs/xfs/xfs_iunlink_item.h`
- Purpose: type and prototype definitions for the iunlink log item.
- Important symbols: `struct xfs_iunlink_item` stores the base `xfs_log_item`, target inode/perag, and old/new AG inode linkage values; `xfs_iunlink_log_inode` is the public constructor/attach function.
- Integration/dependencies: included by code that needs to enqueue unlinked-list pointer updates into a transaction.
- Risks: structure fields directly support precommit validation, so layout/meaning changes affect log-item behavior.
- Study notes: the header is small but makes the deferred-update design explicit.

## `sources/bpf-next/fs/xfs/xfs_iwalk.c`
- Purpose: generic iterator framework for walking allocated inodes or raw inobt records across allocation groups, optionally with parallel workers.
- Important symbols: `struct xfs_iwalk_ag` holds per-walk state including cached inobt records and callback pointers; `xfs_iwalk_ag_start`, `xfs_iwalk_run_callbacks`, and `xfs_iwalk_ag` implement the cursor/cache/callback loop; public entrypoints are `xfs_iwalk`, `xfs_iwalk_threaded`, and `xfs_inobt_walk`.
- Integration/dependencies: depends on AGI/inobt access, perag iteration, empty transactions for safe recursive buffer locking, pwork threading, and inode-cluster readahead via `xfs_iwalk_ichunk_ra`.
- Risks: callbacks are allowed to do arbitrary work, so the walker cannot hold inobt cursor state across callback execution; that is why records are cached first. Corruption checks enforce monotonic forward progress through inobt records. Threaded mode hands perag references and empty transactions to worker contexts.
- Study notes: `xfs_iwalk_adjust_start` fakes already-walked inodes as free to support resume-in-the-middle semantics. Prefetch sizing intentionally caps memory/readahead to practical limits.

## `sources/bpf-next/fs/xfs/xfs_iwalk.h`
- Purpose: public API for inode and inobt walking.
- Important symbols: `xfs_iwalk_fn`, `xfs_inobt_walk_fn`, `xfs_iwalk`, `xfs_iwalk_threaded`, `xfs_inobt_walk`, and the `XFS_IWALK_SAME_AG` flag.
- Integration/dependencies: used by bulkstat/inumbers and any XFS code needing filesystem-wide inode traversal.
- Risks: callback return conventions are part of the control flow contract; `-ECANCELED` is reserved as a caller-driven early-stop signal.
- Study notes: the API surface is deliberately small, with most complexity hidden in the cache-and-restart implementation in `xfs_iwalk.c`.
