## `sources/bpf-next/fs/xfs/xfs_exchrange.c`
- Implements `XFS_IOC_EXCHANGE_RANGE`, plus the two-phase commit helpers `xfs_ioc_start_commit` / `xfs_ioc_commit_range`; it bridges VFS `struct file`/byte-range validation with XFS block-map exchange via `xfs_exchmaps_*`.
- Core flow is `xfs_exchange_range` -> `xfs_exchrange_contents` -> `xfs_exchrange_prep` -> `xfs_exchrange_mappings`; notable controls are `XFS_EXCHANGE_RANGE_TO_EOF`, `XFS_EXCHANGE_RANGE_DRY_RUN`, `XFS_EXCHANGE_RANGE_DSYNC`, and private flags for ctime/mtime updates and freshness checking. Dependencies include inode IO/MMAP locking, quota reservation, reflink CoW cancellation, transaction/log commit, and fsnotify.
- Main risks are lock/flush ordering correctness, alignment handling for non-power-of-two realtime extents, quota retry paths (`QRETRY_IP1/IP2`), and freshness semantics based on inode number/generation/ctime/mtime snapshots. Study note: the code explicitly separates generic file-level validation from XFS-specific fork/mapping exchange, which is the cleanest entry point for understanding behavior.

## `sources/bpf-next/fs/xfs/xfs_exchrange.h`
- Declares the internal exchange-range state carrier `struct xfs_exchrange`, private flag bits, ioctl entrypoints, and small helper APIs for inode locking and resource estimation.
- Important symbols are `__XFS_EXCHANGE_RANGE_UPD_CMTIME1/2`, `__XFS_EXCHANGE_RANGE_CHECK_FRESH2`, and `XFS_EXCHANGE_RANGE_PRIV_FLAGS`; the struct stores both user-requested offsets/length/flags and file2 freshness metadata.
- Integration role is narrow: this header is the contract between ioctl/front-end code and lower-level exchange-map helpers. Study note: private flags live in the high bits, intentionally separated from UAPI flags.

## `sources/bpf-next/fs/xfs/xfs_export.c`
- Provides XFS `export_operations` for NFS/exportfs: filehandle encoding, filehandle decode to dentry/parent, parent lookup, and metadata commit forcing.
- Key logic is `xfs_fs_encode_fh` choosing 32-bit vs 64-bit fileid layouts depending on inode-number mode, and `xfs_nfs_get_inode` turning exported inode/generation pairs into live inodes while translating stale/corrupt lookup failures to `-ESTALE`. Dependencies include `xfs_iget`, unlinked-inode reload, dentry alias creation, and optional block export ops.
- Risks are all in handle stability and stale-handle behavior: generation mismatches, private inodes, and corrupted inode clusters must degrade cleanly. Study note: `xfs_fileid_length` and `XFS_FILEID_TYPE_64FLAG` drive the on-wire ABI.

## `sources/bpf-next/fs/xfs/xfs_export.h`
- Defines XFS-specific NFS filehandle format notes, packed `struct xfs_fid64`, and the exported inode lookup helper `xfs_nfs_get_inode`.
- The header documents all wire formats, including parent-containing variants and the 64-bit inode-number flag `XFS_FILEID_TYPE_64FLAG`.
- Integration role is ABI-facing documentation plus the small type definition used by export/handle code. Risk/study note: the packed layout matters because these fields go on the wire.

## `sources/bpf-next/fs/xfs/xfs_extent_busy.c`
- Implements the per-group “busy extent” tracker used to prevent immediate reuse of recently freed extents until log/discard state is safe; storage is an rbtree plus list plus generation/waitqueue in `struct xfs_extent_busy_tree`.
- Main operations are insert/search/reuse/trim/clear/flush/wait. `xfs_extent_busy_update_extent` is the critical allocator interaction: it may shrink/remove busy records, force the log, or defer on discard-in-progress. Dependencies include transaction busy lists, `xfs_log_force`, AG/rtgroup iteration, and discard state flags.
- Risks center on concurrency and correctness under memory reuse pressure: tree/list immutability constraints prevent splitting entries, forcing retries and log pushes; `busy_gen`/waitqueue semantics are subtle and callers must recheck state after wakeup. Study note: the code treats “busy” as both allocation exclusion and deferred discard bookkeeping.

## `sources/bpf-next/fs/xfs/xfs_extent_busy.h`
- Declares the busy-extent data structures, flag bits, public APIs, sorting helper, and the `xfs_group_has_extent_busy` policy macro.
- Important symbols are `struct xfs_extent_busy`, `struct xfs_busy_extents`, `XFS_EXTENT_BUSY_DISCARDED`, and `XFS_EXTENT_BUSY_SKIP_DISCARD`.
- Integration role is allocator/log/discard coordination across AGs and RT groups. Study note: zoned RT groups opt out of busy tracking because zone reset semantics already serialize block reuse.

## `sources/bpf-next/fs/xfs/xfs_extfree_item.c`
- Implements deferred extent-free intent/done logging: EFI/EFD allocation, formatting, release, deferred-op plumbing, recovery, relogging, and RT/AGFL specializations.
- Core symbols are `struct xfs_efi_log_item`, `struct xfs_efd_log_item`, `xfs_extent_free_defer_type`, `xfs_agfl_free_defer_type`, and `xfs_rtextent_free_defer_type`. Dependencies span log item ops, AIL lifetime, deferred-op engine, extent free routines, log recovery, RT group locking, and corruption validation of recovered extents.
- Highest-risk areas are refcount/lifetime ordering between EFI and EFD, cross-arch log-format copying (`32`/`64` variants), and `-EAGAIN` transaction-roll handling via `xfs_efd_from_efi`. Study note: this file is a good example of XFS intent-item protocol design.

## `sources/bpf-next/fs/xfs/xfs_extfree_item.h`
- Declares kernel-only EFI/EFD in-core formats, cache globals, size helpers, and the small public API for deferred extent-free setup and log-space accounting.
- Important symbols are `XFS_EFI_MAX_FAST_EXTENTS`, `XFS_EFD_MAX_FAST_EXTENTS`, `xfs_efi_log_item_sizeof`, and `xfs_efd_log_item_sizeof`.
- Integration role is to expose the logging/deferred-free contract to other XFS subsystems. Study note: the long comment explains the two-reference EFI lifetime model, which is essential for reading the `.c` file.

## `sources/bpf-next/fs/xfs/xfs_file.c`
- This is the main XFS file-operations implementation: read/write iterators, fsync, mmap fault paths, direct I/O, DAX, fallocate, reflink remap, open/release, and directory readdir/open/fsync wiring.
- Important branches are buffered vs DIO vs DAX writes, zoned-device special handling, atomic-write support, EOF zeroing, and fallocate modes (`PUNCH_HOLE`, `ZERO_RANGE`, `INSERT_RANGE`, `COLLAPSE_RANGE`, `UNSHARE_RANGE`, `ALLOCATE_RANGE`). Dependencies are extensive: iomap, dax, reflink, zone allocation, inode/layout locks, writeback, log forcing, and VFS notifications/sync helpers.
- Risks are mostly in lock-mode transitions and end-io size updates: shared-to-exclusive IOLOCK upgrades, `inode_dio_wait` placement, unaligned DIO retry logic, COW/unwritten conversion completion, and zoned space reservation accounting. Study note: read `xfs_file_write_checks` and the DIO helpers first; they explain most write-path invariants.

## `sources/bpf-next/fs/xfs/xfs_file.h`
- Small public header exporting `xfs_file_operations`, `xfs_dir_file_operations`, and the allocation-unit alignment helper `xfs_is_falloc_aligned`.
- Integration role is to let inode/superblock setup reference the file ops and shared fallocate-alignment helper.
- Study note: the header is intentionally thin; almost all behavioral detail lives in `xfs_file.c`.

## `sources/bpf-next/fs/xfs/xfs_filestream.c`
- Implements filestream placement heuristics: associating parent directories with preferred AGs to keep related file allocations clustered while balancing free space.
- Core flow is lookup/create of MRU-backed associations keyed by parent inode, then AG selection via `xfs_filestream_pick_ag`; notable state is `pag->pagf_fstrms`, `m_filestream`, and low-space / userdata selection flags. Dependencies include MRU cache, per-AG free-space probing, parent dentry lookup, and block allocator adjacency hints.
- Risks are heuristic rather than correctness-only: AG contention, stale associations, and low-space fallback can degrade locality. Study note: the association lifetime is managed through MRU expiry and per-AG active references, not permanent inode metadata.

## `sources/bpf-next/fs/xfs/xfs_filestream.h`
- Declares filestream mount/unmount hooks, deassociation, AG selection API, and `xfs_inode_is_filestream`.
- Important symbol is the inline policy helper: filestream behavior is enabled either filesystem-wide or via per-inode `XFS_DIFLAG_FILESTREAM`.
- Integration role is allocator policy selection. Study note: this header mostly exposes the policy toggle point.

## `sources/bpf-next/fs/xfs/xfs_fsmap.c`
- Implements `GETFSMAP` querying over data/log/realtime devices, translating internal rmap/bnobt/rtbitmap records into generic `struct fsmap` output, including continuation keys and hole synthesis.
- Key pieces are the internal representations (`struct xfs_fsmap`, `struct xfs_fsmap_irec`, `struct xfs_getfsmap_info`), owner translation helpers, and per-device backends (`datadev_rmapbt`, `datadev_bnobt`, `logdev`, `rtdev_rtbitmap`, `rtdev_rmapbt`). Dependencies include rmap/refcount/bnobt cursors, AG/rtgroup iteration, privilege checks for rmap-backed visibility, and repeated userspace copyout buffering.
- Risks are in continuation semantics and synthetic-gap correctness: low-key bumping differs for shareable vs unshareable mappings, device numbering changes when RT is internal, and counting mode vs record mode have different behaviors. Study note: start with `xfs_ioc_getfsmap` and then `xfs_getfsmap`; most helpers exist to preserve ordering and pagination guarantees.

## `sources/bpf-next/fs/xfs/xfs_fsmap.h`
- Defines the internal fsmap key/record structures and declares `xfs_ioc_getfsmap`.
- Important fields are block-based `fmr_offset`/`fmr_length` in `struct xfs_fsmap` and the daddr/rmap hybrid fields in `struct xfs_fsmap_irec`.
- Integration role is the private ABI between ioctl front-end and backend walkers. Study note: unlike userspace `fsmap`, these structures store filesystem-block units internally.

## `sources/bpf-next/fs/xfs/xfs_fsops.c`
- Implements filesystem-wide operations: growfs data/log handling, reserved-block accounting, “going down” shutdown control, AG metadata reservation setup/teardown, and the core forced-shutdown reporter.
- Important flows are `xfs_growfs_data_private` for AG creation/extension/shrink preparation, `xfs_reserve_blocks` for reserve-pool resizing under `m_sb_lock`, and `xfs_do_force_shutdown` for one-time shutdown state transition plus log/health reporting. Dependencies include per-AG init/free, superblock transaction updates, log shutdown/force, health monitor reporting, and capability/mutex gating.
- Risks are high because these paths mutate global geometry/state: growfs has staged non-transactional header writes followed by transactional superblock commit, shrink support is still restricted, and reserve-pool math must tolerate concurrent free-counter drift. Study note: this file is the main control plane for whole-filesystem lifecycle transitions.

## `sources/bpf-next/fs/xfs/xfs_fsops.h`
- Declares growfs, reserve-block, shutdown, and AG metadata reservation interfaces.
- Integration role is straightforward: it exposes the fs-wide operational entrypoints used by ioctl and mount/unmount code.
- Study note: the header reflects that `xfs_fsops.c` is global-control logic, not per-inode/per-AG data-path code.

## `sources/bpf-next/fs/xfs/xfs_globals.c`
- Defines global/tunable XFS parameters (`xfs_params`) and non-sysctl global behavior knobs (`xfs_globals`).
- Important configuration includes timers (`syncd_timer`, `fstrm_timer`, `blockgc_timer`), inheritance defaults, `rotorstep`, error level/panic mask, and bulk-load slack defaults.
- Integration role is centralized runtime configuration consumed across the XFS codebase. Risk/study note: even with `CONFIG_SYSCTL=n`, these globals still exist and are used directly.

## `sources/bpf-next/fs/xfs/xfs_handle.c`
- Implements privileged handle-based operations: path/fd to handle conversion, open/readlink by handle, handle-based attr list/multi-op, and parent-pointer retrieval for inodes or handles.
- Important symbols are `xfs_filehandle_init`, `xfs_khandle_to_dentry` / `_inode`, `xfs_ioc_attr_list`, `xfs_attrmulti_by_handle`, and `xfs_ioc_getparents(_by_handle)`. Dependencies include exportfs/NFS inode decoding, VFS open/readlink, XFS xattr/parent-pointer machinery, and capability checks (`CAP_SYS_ADMIN` everywhere important).
- Risks are ABI and privilege sensitive: handle validation must reject bad sizes/types, direct inode lookup avoids full dentry-tree reconstruction for `GETPARENTS`, and attr-list cursor/buffer packing must be exact. Study note: this file mixes older handle ioctls with newer parent-pointer enumeration; they share the same privileged handle plumbing.

## `sources/bpf-next/fs/xfs/xfs_handle.h`
- Declares the handle-based ioctl helpers for attrs, filehandle lookup/open/readlink, single attr op dispatch, and getparents operations.
- Integration role is the private interface used by ioctl dispatch code.
- Study note: the API surface maps almost one-to-one with the major command groups implemented in `xfs_handle.c`.

## `sources/bpf-next/fs/xfs/xfs_health.c`
- Implements health/sickness tracking for filesystem-wide, per-group, and per-inode metadata; it also translates internal sick bits to ioctl-visible geometry/bulkstat flags and emits shutdown/unmount warnings.
- Important APIs are `xfs_*_mark_sick/corrupt/healthy`, `xfs_*_measure_sickness`, `xfs_health_unmount`, and the mask translators such as `xfs_healthmon_fs_mask` and `xfs_bulkstat_health`. Dependencies include `fserror_report_*`, health monitor reporting, AG/rtgroup iteration, and tracepoints.
- Risks are mostly semantic: callers must use the right mask domain (fs/ag/rtgroup/inode), secondary sickness bits are auto-cleared based on primary state, and unmount special-cases `XFS_SICK_FS_COUNTERS` to avoid forcing administrators into dirty-log repair workflows. Study note: this file is the state-machine layer for “known bad / checked / healed” metadata reporting.
