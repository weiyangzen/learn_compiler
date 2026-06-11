## `sources/bpf-next/fs/nfs/proc.c`
- Purpose: NFSv2 client RPC glue. This file maps VFS-level inode/file operations to synchronous SunRPC calls and publishes them through `nfs_v2_clientops`, the protocol dispatch table consumed by the generic NFS client.
- Important symbols/configuration: `nfs_proc_get_root/getattr/setattr/lookup/...` build `rpc_message` structs around `nfs_procedures[...]`; `nfs_createdata` packages CREATE/MKDIR/MKNOD request/response state; `nfs_read_done` and `nfs_write_done` finish paged I/O; `nfs_lock_check_bounds` enforces 32-bit NFSv2 lock offsets; `commit_*` handlers `BUG()` because NFSv2 has no COMMIT RPC.
- Dependencies/integration: Relies on `rpc_call_sync`, XDR procedure tables, inode helpers like `nfs_instantiate`, `nfs_add_or_obtain`, `nfs_refresh_inode`, and generic VFS ops tables (`nfs_dir_inode_operations`, `nfs_file_inode_operations`). It is the v2-specific backend behind the generic NFS client state machine.
- Risks/study notes: Many paths assume NFSv2 protocol limitations: 32-bit max file size/lock range, SYMLINK lacking returned attrs, `mknod` piggybacking on CREATE, and no COMMIT/delegation support. Several helpers manually retry with default auth, so auth/client selection matters when studying mount/setup behavior.

## `sources/bpf-next/fs/nfs/read.c`
- Purpose: Read-side page-cache and readahead engine for the NFS client. It allocates `nfs_pgio_header`s, batches folios into `nfs_pageio_descriptor`s, submits READ RPCs, and completes or retries them.
- Important symbols/configuration: `nfs_pageio_init_read`, `nfs_pageio_complete_read`, `nfs_read_add_folio`, `nfs_do_read_folio`, and `nfs_readahead` are the main entry points; `nfs_async_read_completion_ops` wires cleanup/completion; `nfs_readpage_retry/result` handles short reads and pNFS fallback; `nfs_rdata_cachep` is the slab cache for read headers.
- Dependencies/integration: Uses generic NFS pgio/pageio infrastructure, netfs/fscache helpers, tracing, stats, and optional pNFS layout driver `pg_read_ops`. `NFS_PROTO(inode)->read_done` delegates protocol-specific post-RPC handling back to `proc.c`/v3/v4 backends.
- Risks/study notes: EOF and short-read handling is subtle: zero-filling is driven by `good_bytes` and `NFS_IOHDR_EOF`, not just RPC status. The file assumes one read mirror only; mirrored reads are warned against. Context error propagation uses `ctx->error` and folio lock state, so completion ordering matters.

## `sources/bpf-next/fs/nfs/super.c`
- Purpose: NFS client superblock lifecycle, mount/remount negotiation, mount-option reporting, and global filesystem registration.
- Important symbols/configuration: `nfs_sops` defines superblock ops; `register_nfs_fs`/`unregister_nfs_fs` register v2/v3/v4 filesystems plus sysctl/shrinker hooks; `nfs_try_mount_request`, `nfs_request_mount`, and `nfs_try_get_tree` drive mountd-assisted setup; `nfs_fill_super`, `nfs_get_tree_common`, and `nfs_reconfigure` finalize or revalidate a superblock; many `module_param*` exports expose NFSv4 tunables.
- Dependencies/integration: Talks to RPC clients, mount protocol helpers, security mount options, fscache, sysfs, and per-server/client structures. It is the bridge between `fs_context`/VFS mount APIs and protocol-specific `rpc_ops->create_server`.
- Risks/study notes: Mount sharing rules are strict and spread across address, fsid, user namespace, security options, auth flavor, and many mount flags. `nfs_try_mount_request` also performs auth-flavor fallback logic that can materially change transport/auth behavior even without an explicit `sec=` option.

## `sources/bpf-next/fs/nfs/symlink.c`
- Purpose: Minimal symlink target caching and `get_link` support for NFS inodes using page cache folio 0.
- Important symbols/configuration: `nfs_symlink_filler` fills a folio via `NFS_PROTO(inode)->readlink`; `nfs_get_link` handles both RCU and non-RCU pathwalk modes and installs `page_put_link` in the delayed-call cleanup; `nfs_symlink_inode_operations` exposes `get_link/getattr/setattr`.
- Dependencies/integration: Depends on mapping revalidation helpers, page-cache helpers (`filemap_get_folio`, `read_cache_folio`), and protocol `readlink` callbacks.
- Risks/study notes: RCU pathwalk is intentionally conservative: any stale or non-uptodate folio returns `-ECHILD` to force a ref-walk retry. The implementation assumes symlink contents fit in the single cached folio path used here.

## `sources/bpf-next/fs/nfs/sysctl.c`
- Purpose: Registers the small `/proc/sys/fs/nfs` sysctl surface for client tuning.
- Important symbols/configuration: `nfs_cb_sysctls[]` exposes `nfs_mountpoint_timeout` via `proc_dointvec_jiffies` and `nfs_congestion_kb` via `proc_dointvec`; `nfs_register_sysctl` and `nfs_unregister_sysctl` manage the table lifetime.
- Dependencies/integration: Called from NFS filesystem registration in `super.c`; the exported variables themselves live elsewhere in client code.
- Risks/study notes: Only registration is here; semantics of the tunables come from other files. `nfs_congestion_kb` directly affects writeback throttling logic in `write.c`.

## `sources/bpf-next/fs/nfs/sysfs.c`
- Purpose: Builds the NFS sysfs tree for global, per-netns, and per-server objects, and exposes server control/identity attributes like shutdown and implementation ID.
- Important symbols/configuration: `nfs_sysfs_init/exit` create the top-level `fs/nfs` kset; `nfs_netns_sysfs_setup/destroy` manage netns-visible `identifier`; `shutdown_store` marks `NFS_MOUNT_SHUTDOWN` and cancels RPC clients; `nfs_sysfs_add_server`, `nfs_sysfs_move_server_to_sb`, and `nfs_sysfs_link_rpc_client` manage per-server entries and symlinks.
- Dependencies/integration: Uses kobject/kset infrastructure, net namespace tagging, NLM shutdown, RPC task cancellation, and server/client state from NFS core. `super.c` renames server sysfs entries when a superblock becomes active.
- Risks/study notes: Lifetime handling is nontrivial: two kobjects exist per netns client object, and server shutdown is coordinated across all superblocks of an `nfs_client`. The identifier attribute uses RCU plus `xchg`, so readers/writers depend on correct grace-period cleanup.

## `sources/bpf-next/fs/nfs/sysfs.h`
- Purpose: Public header for the NFS client sysfs subsystem.
- Important symbols/configuration: Defines `CONTAINER_ID_MAXLEN` and `struct nfs_netns_client`; declares setup/teardown, server add/remove/rename, and RPC-client link helpers.
- Dependencies/integration: Shared by NFS client code that needs to create or move sysfs representations for servers and net namespaces.
- Risks/study notes: The header exposes object-layout details (`kobject`, `nfs_net_kobj`, `identifier`) that must match the lifetime rules implemented in `sysfs.c`.

## `sources/bpf-next/fs/nfs/unlink.c`
- Purpose: Implements client-side “sillyrename” and asynchronous unlink/rename machinery used when unlinking open files on state-light NFS protocols.
- Important symbols/configuration: `nfs_async_unlink`, `nfs_complete_unlink`, `nfs_async_rename`, and `nfs_sillyrename` are the key flows; `nfs_unlink_ops` and `nfs_rename_ops` provide RPC completion/release callbacks; `DCACHE_NFSFS_RENAMED` marks dentries with queued sillydelete state.
- Dependencies/integration: Uses generic RPC task infrastructure, NFS protocol callbacks (`unlink_setup`, `rename_setup`, `*_done`, `*_rpc_prepare`), dcache parallel lookup, superblock active refs, and delegation return hooks.
- Risks/study notes: Correctness depends on dentry state transitions and deferred cleanup. The code transfers opaque `d_fsdata` ownership between dentries, waits on parallel lookup races, and must tolerate unknown rename outcomes by forcing lookup revalidation.

## `sources/bpf-next/fs/nfs/write.c`
- Purpose: Main NFS client writeback, commit, and dirty-page request engine. It tracks per-folio `nfs_page` requests, batches them into WRITE/COMMIT RPCs, and maintains page/inode cache coherency.
- Important symbols/configuration: `nfs_writepages`, `nfs_update_folio`, `nfs_wb_folio`, `nfs_commit_inode`, `nfs_pageio_init_write`, and `nfs_init_commit` are the main entry points; `nfs_async_write_completion_ops` and `nfs_commit_ops` drive RPC completion; slab+mempool caches (`nfs_wdata_cachep`, `nfs_commit_mempool`, etc.) back write/commit headers; `nfs_congestion_kb` gates congestion behavior.
- Dependencies/integration: Integrates with pagecache folios, writeback control, pNFS layout drivers, fscache, localio commit fast paths, lock contexts, RPC transport priority, and protocol callbacks (`write_setup`, `write_done`, `commit_setup`, `commit_done`).
- Risks/study notes: This is the densest state machine in the subset. Key subtleties are page-group joining and subrequest destruction, short-write retry rules, stable-vs-unstable commit transitions, request ownership/lockowner compatibility, and inode/page-private lifetime. Many bugs here would be latent races rather than simple return-code issues.

## `sources/bpf-next/fs/nfs_common/Makefile`
- Purpose: Kbuild manifest for NFS code shared by client and server.
- Important symbols/configuration: Builds `nfs_acl.o` when `CONFIG_NFS_ACL_SUPPORT`, `nfs_localio.o` from `nfslocalio.o localio_trace.o` when `CONFIG_NFS_COMMON_LOCALIO_SUPPORT`, `grace.o` with `CONFIG_GRACE_PERIOD`, `nfs_ssc.o` with `CONFIG_NFS_V4_2_SSC_HELPER`, and `common.o` with `CONFIG_NFS_COMMON`. `CFLAGS_localio_trace.o += -I$(src)` supports local trace header inclusion.
- Dependencies/integration: This is the configuration join point between NFS client/server common libraries and Kconfig selections in client/server trees.
- Risks/study notes: The split between `CONFIG_NFS_COMMON_LOCALIO_SUPPORT` here and `CONFIG_NFS_LOCALIO` in server/client code is worth tracking when studying which LOCALIO pieces are always available versus endpoint-specific.

## `sources/bpf-next/fs/nfs_common/common.c`
- Purpose: Shared status/errno translation helpers for NFSv2/v3/v4 and LOCALIO.
- Important symbols/configuration: `nfs_stat_to_errno`, `nfs4_stat_to_errno`, and `nfs_localio_errno_to_nfs4_stat` are the exported conversion entry points; tables `nfs_errtbl`, `nfs4_errtbl_common`, `nfs4_errtbl`, and `nfs4_errtbl_localio` encode the mapping policy.
- Dependencies/integration: Used by both client and server/common code to normalize protocol status handling, especially when translating between Linux errno space and on-wire NFSv4 status values.
- Risks/study notes: Mapping policy is intentionally asymmetric: LOCALIO prefers “logical reverse mappings” for errno-to-NFS status and differs from client-side receive mappings. Unknown NFSv4 errors above 10000 are returned as negative raw status for higher-level recovery logic.

## `sources/bpf-next/fs/nfs_common/grace.c`
- Purpose: Shared grace-period bookkeeping for lockd and NFSv4 across network namespaces.
- Important symbols/configuration: `locks_start_grace`, `locks_end_grace`, `locks_in_grace`, and `opens_in_grace` manipulate/query the per-net `grace_list`; `grace_net_ops` registers a pernet list-head slot under `grace_net_id`.
- Dependencies/integration: Consumed by lock managers and NFSD layout code; uses a global `grace_lock` plus per-net storage via `net_generic`.
- Risks/study notes: `opens_in_grace` is stricter than general lock grace only when a `lock_manager` sets `block_opens`. The list discipline assumes callers safely pair start/end even across repeated calls.

## `sources/bpf-next/fs/nfs_common/localio_trace.c`
- Purpose: Tracepoint instantiation unit for NFS LOCALIO trace events.
- Important symbols/configuration: `#define CREATE_TRACE_POINTS` before including `localio_trace.h` causes actual tracepoint definitions to be emitted here.
- Dependencies/integration: Built only when LOCALIO common support is enabled; depends entirely on the trace header contract.
- Risks/study notes: This file is intentionally tiny; build/include-path issues around trace generation are handled in the Makefile and header.

## `sources/bpf-next/fs/nfs_common/localio_trace.h`
- Purpose: Tracepoint declarations for LOCALIO client enable/disable events.
- Important symbols/configuration: Defines `TRACE_SYSTEM nfs_localio`, event class `nfs_local_client_event`, and concrete events `nfs_localio_enable_client` / `nfs_localio_disable_client`; fields recorded are server hostname and NFS protocol version.
- Dependencies/integration: Included by `nfslocalio.c` for tracing and by `localio_trace.c` for definition emission; depends on generic trace infrastructure and misc trace type helpers.
- Risks/study notes: Only client-level state transitions are traced here; file-level LOCALIO open/close paths are not. `TRACE_INCLUDE_PATH .` means the build directory/include path setup matters.

## `sources/bpf-next/fs/nfs_common/nfs_ssc.c`
- Purpose: Registration hub for server-side SSC helpers to reach client-side NFS operations.
- Important symbols/configuration: Global `nfs_ssc_client_tbl` holds installed ops; `nfs42_ssc_register/unregister` manage NFSv4.2 client SSC ops; `nfs_ssc_register/unregister` manage generic NFS client ops, compiling to no-ops when `CONFIG_NFS_V4_2` is absent.
- Dependencies/integration: Bridges NFSD server-to-server copy support and client modules without forcing a static module dependency.
- Risks/study notes: Registration is pointer assignment only; there is no locking here, so callers rely on module load/unload ordering and higher-level synchronization.

## `sources/bpf-next/fs/nfs_common/nfsacl.c`
- Purpose: Encode/decode Solaris-style NFSv3 ACL protocol payloads to and from Linux POSIX ACLs.
- Important symbols/configuration: `nfsacl_encode` / `nfs_stream_encode_acl` serialize ACLs; `nfsacl_decode` / `nfs_stream_decode_acl` parse them; `xdr_nfsace_encode/decode` implement element conversions; `posix_acl_from_nfsacl` normalizes Solaris minimal ACL quirks by sorting and stripping a synthetic mask when appropriate.
- Dependencies/integration: Uses XDR array helpers, POSIX ACL allocation/sorting APIs, kernel UID/GID conversion, and NFS ACL protocol constants.
- Risks/study notes: The minimal-ACL compatibility shim is easy to miss but central: a 3-entry POSIX ACL is encoded as 4 ACEs to satisfy Solaris expectations. Decode path validates IDs and permission bits carefully, but allocation happens lazily during array decode.

## `sources/bpf-next/fs/nfs_common/nfslocalio.c`
- Purpose: Shared LOCALIO infrastructure that lets NFS client and NFSD cooperate to bypass normal RPC I/O when client and server are local.
- Important symbols/configuration: `nfs_uuid_*` manages per-client UUID lifecycle and locality discovery; `nfs_open_local_fh` / `nfs_close_local_fh` manage cached NFSD file handles; `nfs_localio_enable_client/disable_client` emit trace events; global `nfs_to` is the NFSD operations vector and `nfs_uuids` is the global UUID registry.
- Dependencies/integration: Couples NFS clients, NFSD modules, auth domains, network namespaces, RCU, and module refs. It relies on `nfsd_net_try_get`, `nfsd_open_local_fh`, and related callbacks supplied by the NFSD side.
- Risks/study notes: Lifetime and lock ordering are the core complexity: `nfs_uuid->lock`, global `nfs_uuids_lock`, and per-net local-client locks must be respected. The code intentionally uses RCU-visible NULLing to coordinate concurrent file closure and client teardown.

## `sources/bpf-next/fs/nfsd/Kconfig`
- Purpose: Kconfig surface for the in-kernel NFS server and its optional protocol/features.
- Important symbols/configuration: `NFSD` selects core server dependencies and `NFS_COMMON`; `NFSD_V2`, `NFSD_V3_ACL`, `NFSD_V4`, pNFS layout toggles (`BLOCKLAYOUT`, `SCSILAYOUT`, `FLEXFILELAYOUT`), inter-server copy (`NFSD_V4_2_INTER_SSC`), security labels, legacy client tracking, and experimental `NFSD_V4_POSIX_ACLS`.
- Dependencies/integration: Drives what object files the `fs/nfsd/Makefile` builds and which shared/common helpers are available.
- Risks/study notes: Several options are explicitly deprecated or experimental. `NFSD_V4` pulls in `GRACE_PERIOD` and SSC helper support, which explains why common code in `fs/nfs_common` is compiled for both client and server paths.

## `sources/bpf-next/fs/nfsd/Makefile`
- Purpose: Kbuild manifest for the NFSD server.
- Important symbols/configuration: `ccflags-y += -I$(src)` supports local trace headers; `nfsd-y` lists the core server objects; conditional object lists follow Kconfig for protocol versions, ACLs, pNFS layouts, LOCALIO, and debugfs. The `xdrgen` phony target regenerates checked-in NFSv4.1 XDR sources from `.x` definitions.
- Dependencies/integration: Ties server feature selection from Kconfig to compiled units and documents the workflow for generated XDR code.
- Risks/study notes: The generated `nfs4xdr_gen.{h,c}` files are source-controlled; normal builds do not regenerate them. This matters if studying ABI/wire changes because the checked-in generated sources, not the `.x` spec alone, are what the kernel builds.

## `sources/bpf-next/fs/nfsd/acl.h`
- Purpose: Header for NFSD’s NFSv4 ACL conversion/encoding helpers.
- Important symbols/configuration: Declares byte-sizing and who-string helpers plus `nfsd4_get_nfs4_acl`, `nfsd4_acl_to_attr`, and `sort_pacl_range`.
- Dependencies/integration: Used by NFSD NFSv4 ACL implementation and XDR attribute assembly.
- Risks/study notes: This header shows the ACL path is split between opaque `struct nfs4_acl` handling and conversion into `struct nfsd_attrs`; implementation details are elsewhere.

## `sources/bpf-next/fs/nfsd/auth.c`
- Purpose: Maps incoming RPC credentials plus export policy into the effective Linux credentials used by an NFSD worker thread.
- Important symbols/configuration: `nfsexp_flags` picks export flags by pseudoflavor; `nfsd_setuser` constructs override creds, applies `ALLSQUASH`/`ROOTSQUASH`, substitutes anonymous uid/gid when needed, updates group lists, and adjusts effective capabilities with `cap_drop_nfsd_set` / `cap_raise_nfsd_set`.
- Dependencies/integration: Relies on `svc_cred`, `svc_export`, kernel cred APIs, export flavor tables, and current-thread credential override semantics.
- Risks/study notes: This function mutates task creds by first reverting any prior override, then installing a new one. Group handling differs sharply by squash mode, so export flavor configuration materially affects permission behavior.

## `sources/bpf-next/fs/nfsd/auth.h`
- Purpose: Minimal public declaration for NFSD credential switching.
- Important symbols/configuration: Declares `nfsd_setuser`.
- Dependencies/integration: Included by NFSD code that needs to execute VFS operations under client credentials.
- Risks/study notes: The brevity is intentional; all policy lives in `auth.c`.

## `sources/bpf-next/fs/nfsd/blocklayout.c`
- Purpose: NFSD pNFS block/SCSI layout backend. It maps files to storage extents, encodes GETDEVICEINFO/LAYOUTGET responses, handles LAYOUTCOMMIT, and for SCSI layouts fences misbehaving clients with persistent reservations.
- Important symbols/configuration: `nfsd4_block_map_extent`, `nfsd4_block_proc_layoutget`, and `nfsd4_block_commit_blocks` are the core block helpers; `bl_layout_ops` and `scsi_layout_ops` publish layout driver ops; SCSI-specific helpers manage per-client fence state (`cl_dev_fences`, `NFSD_MDS_PR_FENCED`, `nfsd4_scsi_fence_client`) and PR keys derived from client IDs.
- Dependencies/integration: Uses exportfs block mapping/commit hooks, iomap, grace-period checks, block device PR ops, deviceid helpers, NFSv4 compound/layout structures, and server tracepoints.
- Risks/study notes: Alignment and `lg_maxcount` checks are strict and protocol-driven. The SCSI fence path is subtle: it distinguishes transport/local errors from cases where the PR preempt may already have taken effect, to avoid infinite retry loops.

## `sources/bpf-next/fs/nfsd/blocklayoutxdr.c`
- Purpose: XDR codec for NFSD block and SCSI pNFS layout payloads.
- Important symbols/configuration: `nfsd4_block_encode_layoutget` serializes extent arrays; `nfsd4_block_encode_getdeviceinfo` plus `nfsd4_block_encode_volume` emit device descriptions; `nfsd4_block_decode_layoutupdate` and `nfsd4_scsi_decode_layoutupdate` parse client layoutcommit updates into `iomap` arrays with alignment validation.
- Dependencies/integration: Called by `blocklayout.c` layout ops; depends on `xdr_stream`, server XDR helpers, deviceid encoding, and pNFS block/scsi wire sizes from the header.
- Risks/study notes: Decode paths trust only tightly size-checked buffers and reject any non-`PNFS_BLOCK_READWRITE_DATA` block extent state. Allocation failures map to protocol delay/resource errors rather than generic I/O failures.

## `sources/bpf-next/fs/nfsd/blocklayoutxdr.h`
- Purpose: Shared declarations and wire-structure definitions for NFSD block/scsi layout XDR handling.
- Important symbols/configuration: Defines on-wire size constant `PNFS_BLOCK_LAYOUT4_SIZE`, extent/range/layout/deviceaddr structs, and `PNFS_BLOCK_UUID_LEN` cap; declares encode/decode entry points.
- Dependencies/integration: Included by layout implementation and XDR codec units.
- Risks/study notes: The flexible-array structs (`extents[]`, `volumes[]`) are counted by explicit `nr_*` fields; allocation code in `.c` uses this contract heavily.

## `sources/bpf-next/fs/nfsd/cache.h`
- Purpose: Interface and data structure definitions for NFSD’s duplicate reply cache.
- Important symbols/configuration: `struct nfsd_cacherep` stores request key material, reply state/type, and either a reply vector or status; enums define cache state (`RC_UNUSED/INPROG/DONE`), lookup outcomes (`RC_DROPIT/REPLY/DOIT`), and reply types (`RC_NOCACHE/REPLSTAT/REPLBUFF`); `RC_EXPIRE` and `RC_CSUMLEN` tune cache behavior.
- Dependencies/integration: Used by NFSD request dispatch paths to deduplicate retransmitted requests and replay cached replies.
- Risks/study notes: Space optimization is explicit: `sockaddr_in6` is used instead of `sockaddr_storage`. The key layout is cacheline-conscious, suggesting hot-path sensitivity.

## `sources/bpf-next/fs/nfsd/current_stateid.h`
- Purpose: Header declaring helpers for maintaining the “current stateid” during NFSv4 compound processing.
- Important symbols/configuration: Declares setters for open/lock/close/downgrade stateids and getters for operations like `READ`, `WRITE`, `SETATTR`, `LOCKU`, `FREE_STATEID`, and `DELEGRETURN`; also `clear_current_stateid`.
- Dependencies/integration: Used by NFSD NFSv4 compound state machinery and XDR op unions.
- Risks/study notes: This header shows NFSD tracks per-compound implicit stateid flow, but implementation and validation rules are outside the visible subset.

## `sources/bpf-next/fs/nfsd/debugfs.c`
- Purpose: Debugfs control surface for selected NFSD read/write I/O behaviors.
- Important symbols/configuration: Creates `/sys/kernel/debug/nfsd/{disable-splice-read,io_cache_read,io_cache_write}` and, for v4, `delegated_timestamps`; getter/setter pairs enforce constraints such as disabling splice-read when direct/dontcache read modes are selected.
- Dependencies/integration: Mutates global NFSD tuning variables such as `nfsd_disable_splice_read`, `nfsd_io_cache_read`, `nfsd_io_cache_write`, and `nfsd_delegts_enabled`.
- Risks/study notes: These settings take immediate global effect across all NFSD namespaces/exports. The setters encode policy coupling, so read-mode changes can implicitly rewrite splice behavior.
