## `sources/bpf-next/fs/nfs/dir.c`
- Purpose: core NFS directory/VFS implementation. It wires directory `file_operations`, maintains readdir cache state, handles lookup/revalidation/open/create/remove/rename/symlink/link, and implements an inode-scoped access-permission cache.
- Important symbols: `nfs_dir_operations`, `nfs_dir_aops`, `nfs_opendir()/nfs_closedir()/nfs_readdir()`, `struct nfs_open_dir_context`, `struct nfs_cache_array`, `nfs_lookup_revalidate*()`, `nfs_lookup()`, `nfs_atomic_open*()`, `nfs_unlink()/nfs_rename()`, `nfs_access_*()`.
- Readdir design: directory entries are cached in folios as `nfs_cache_array` objects keyed by hashed cookies (`nfs_readdir_folio_cookie_hash`). It fills from RPC/XDR (`nfs_readdir_xdr_filler()`, `nfs_readdir_folio_filler()`), validates by change attribute, and falls back to `uncached_readdir()` when cookies disappear or page-cache search fails.
- Lookup/revalidation design: dentries carry a directory verifier in `dentry->d_time`; revalidation compares it against the parent change attribute and may force on-the-wire lookup/inode revalidation. There is special handling for delegations, case-insensitive servers, negative dentries, RCU walk, and blocked dentries during unlink/rename.
- Mutation paths: `nfs_do_create`, `nfs_mknod`, `nfs_mkdir`, `nfs_rmdir`, `nfs_unlink`, `nfs_symlink`, `nfs_link`, `nfs_rename` all coordinate VFS dcache state with RPC results. `block_revalidate()/unblock_revalidate()` temporarily gate lookup during destructive ops; sillyrename is used for busy unlinks/rename targets.
- Access cache: per-inode RB-tree + LRU keyed by `cred`/groups, with shrinker support and tunable `nfs_access_max_cachesize`. `nfs_do_access()` prefers cached access bits, falls back to server `ACCESS`, then maps NFS access masks to Linux `MAY_*`.
- Dependencies/integration: heavy use of `NFS_PROTO(...)` RPC ops, VFS dentry/inode APIs, page cache/folio APIs, XDR decode helpers, delegation helpers, tracepoints, and pNFS-aware commit/info invalidation helpers.
- Risks/study notes: this file mixes several subsystems, so lock/RCU ordering matters. Readdir correctness depends on cookie ordering/verifier handling; cache hash collisions are tolerated by validation/reinit but can cause churn. Good study slices are: `nfs_readdir()` state machine, `nfs_do_lookup_revalidate()`, and the unlink/rename blocking protocol around `d_fsdata`.

## `sources/bpf-next/fs/nfs/direct.c`
- Purpose: uncached/direct I/O path for NFS reads, writes, and swap I/O. It bypasses page-cache data caching while still coordinating completion, commit, and inode size/state updates.
- Important symbols: `struct nfs_direct_req`, `nfs_file_direct_read()`, `nfs_file_direct_write()`, `nfs_swap_rw()`, `nfs_direct_wait()`, `nfs_direct_complete()`, `nfs_direct_write_completion()`, `nfs_direct_commit_complete()`, `nfs_init_directcache()/nfs_destroy_directcache()`.
- Request lifecycle: `nfs_direct_req_alloc()` allocates a slab-backed request with `kref`, completion, work item, commit-info, and lock/open contexts. Async completions decrement `io_count`; final completion signals the caller and releases resources.
- Read path: `nfs_direct_read_schedule_iovec()` pins user pages via `iov_iter_get_pages_alloc2()`, builds `nfs_page` requests, submits them via `nfs_pageio_init_read()`, and read completion accounts bytes, marks pages dirty for user-backed iterators when needed, and updates delegated atime.
- Write path: `nfs_direct_write_schedule_iovec()` builds `nfs_page` writes and submits them with conditional stability. Completion may require follow-on commit (`NFS_ODIRECT_DO_COMMIT`) or rescheduling (`NFS_ODIRECT_RESCHED_WRITES`), handled by workqueue-driven state transitions.
- Integration role: called from `file.c` for `IOCB_DIRECT` and swap operations; it also hooks into pNFS commit plumbing via `nfs_commit_info`, `pnfs_*_commit_info`, and `nfs_pageio` completion ops.
- Dependencies: NFS page/request APIs, inode direct-I/O begin/end accounting, writeback/commit helpers, workqueues (`nfsiod_workqueue`), lock contexts, fscache invalidation, and generic VFS sync helpers.
- Risks/study notes: the tricky parts are partial/truncated I/O accounting (`max_count`, `count`, `error`), refcounting between `kref` and `io_count`, and write retry/commit state transitions. Good entry points are `nfs_file_direct_write()` and the `nfs_direct_write_completion() -> queue_work() -> nfs_direct_write_schedule_work()` chain.

## `sources/bpf-next/fs/nfs/dns_resolve.c`
- Purpose: resolves NFS hostnames to socket addresses, with two build-time implementations.
- `CONFIG_NFS_USE_KERNEL_DNS` path: `nfs_dns_resolve_name()` is a thin wrapper around `dns_query()` and `rpc_pton()`. It is simple, synchronous, and has minimal local state.
- Non-kernel-DNS path: implements a SunRPC cache-backed DNS resolver using `struct nfs_dns_ent`, `cache_detail`, per-net namespace registration, rpc_pipefs upcalls, and text-based cache parsing/show helpers.
- Important symbols: `nfs_dns_resolve_name()`, `nfs_dns_resolver_init()/destroy()`, `nfs_dns_resolver_cache_init()/destroy()`, `nfs_dns_parse()`, `nfs_dns_lookup()/update()`, `rpc_pipefs_event()`, `nfs4_dns_resolver_ops`.
- Dependencies/integration: relies on SunRPC cache infrastructure, rpc_pipefs, network namespaces (`nfs_net_id`), `rpc_pton()/rpc_ntop()`, and optional userspace-assisted cache fills through `nfs_cache_upcall()`.
- Risks: cache mode has multiple states (`VALID`, `NEGATIVE`, `PENDING`, expiry/flush handling), so stale or failed upcalls can surface as timeout/ENOENT/ESRCH translations. Parsing is line/text protocol based and rejects malformed TTL/input.
- Study notes: contrast the two compile-time modes; the non-kernel-DNS path is more about cache orchestration than DNS resolution logic itself.

## `sources/bpf-next/fs/nfs/dns_resolve.h`
- Purpose: small interface header for the DNS resolver subsystem.
- Important definitions: `NFS_DNS_HOSTNAME_MAXLEN`, declaration of `nfs_dns_resolve_name()`, and conditional inline stubs for resolver init/cache lifecycle when `CONFIG_NFS_USE_KERNEL_DNS` is enabled.
- Integration role: hides the implementation split from callers. Code can always call resolver init/cache hooks without scattering `#ifdef`s elsewhere.
- Dependencies: expects `struct net` and `struct sockaddr_storage` consumers from kernel networking code.
- Risks/study notes: behavior changes materially with config; in kernel-DNS builds, init/destroy/cache hooks become no-ops, so only name resolution remains active.

## `sources/bpf-next/fs/nfs/export.c`
- Purpose: NFS exportfs bridge. It encodes NFS file handles for export, reconstructs dentries from exported handles, and looks up parent dentries.
- Important symbols: `nfs_export_ops`, `nfs_encode_fh()`, `nfs_fh_to_dentry()`, `nfs_get_parent()`, helper `nfs_exp_embedfh()`.
- Filehandle format: stores fileid high/low, inode type, and an embedded server filehandle in a raw `fid` payload. `nfs_encode_fh()` computes XDR-sized length and returns `FILEID_INVALID` when the caller buffer is too short.
- Lookup path: `nfs_fh_to_dentry()` validates embedded length/type, seeds a minimal `nfs_fattr` with fileid/type, tries inode cache lookup (`nfs_ilookup()`), and otherwise issues server `getattr` before `nfs_fhget()` and `d_obtain_alias()`.
- Parent resolution: `nfs_get_parent()` uses the server `lookupp` RPC op, then instantiates the parent inode from returned fh/fattr.
- Dependencies/integration: plugs into VFS export operations, uses NFS fh/fattr helpers and server RPC ops, and sets export flags like `EXPORT_OP_REMOTE_FS`, `EXPORT_OP_CLOSE_BEFORE_UNLINK`, and `EXPORT_OP_NOLOCKS`.
- Risks/study notes: subtree checking is explicitly disabled; the filehandle layout is tightly coupled to embedded `nfs_fh` sizing and XDR length calculations.

## `sources/bpf-next/fs/nfs/file.c`
- Purpose: primary regular-file VFS implementation for NFS, covering open/read/write/mmap/fsync/locking/page-cache aops/swap activation.
- Important symbols: `nfs_file_operations`, `nfs_file_aops`, `nfs_check_flags()`, `nfs_file_read()`, `nfs_file_write()`, `nfs_write_begin()/nfs_write_end()`, `nfs_file_fsync()`, `nfs_lock()/nfs_flock()`, `nfs_swap_activate()/deactivate()`.
- Direct vs cached I/O: `nfs_check_flags()` forbids `O_APPEND|O_DIRECT`; `nfs_file_read()`/`nfs_file_write()` dispatch direct I/O to `direct.c` and otherwise use generic buffered helpers after NFS-specific revalidation/start-end I/O gating.
- Buffered write path: `nfs_write_begin()` may force read-modify-write when page state/layout requires it; `nfs_write_end()` zero-fills uncovered regions, updates the folio via `nfs_update_folio()`, and tracks write IO/statistics.
- Page-cache integration: address-space ops cover read/readahead/writepages, folio invalidation/release/launder, migration, swap I/O, and dirty/writeback heuristics for NFS private/commit state.
- mmap/write-fault path: `nfs_vm_page_mkwrite()` waits for private state/writeback, flushes incompatible state, and updates the folio before allowing shared writable mappings to dirty it.
- Locking semantics: `nfs_lock()`/`nfs_flock()` integrate local-vs-remote lock policy, flush/sync before lock transitions, and use lock operations as cache coherency points by zapping/revalidating mappings when needed.
- Dependencies/integration: generic VFS/filemap helpers, NFS writeback/revalidation/delegation code, pNFS sync hooks, direct-I/O code, fscache, RPC client swap hooks.
- Risks/study notes: many paths rely on precise invalidation and writeback sequencing. Good study anchors are `nfs_file_write()` for buffered write policy and `nfs_write_begin()/nfs_write_end()` for folio lifecycle.

## `sources/bpf-next/fs/nfs/filelayout/Makefile`
- Purpose: Kbuild glue for the NFSv4.1 pNFS file layout driver module.
- Important configuration: builds `nfs_layout_nfsv41_files.o` when `CONFIG_PNFS_FILE_LAYOUT` is enabled.
- Composition: the module is linked from `filelayout.o` and `filelayoutdev.o`.
- Integration role: this is the build boundary that separates the file-layout driver from the rest of `fs/nfs`.
- Study notes: useful for locating the implementation split between layout policy/I/O (`filelayout.c`) and device decoding/DS selection (`filelayoutdev.c`).

## `sources/bpf-next/fs/nfs/filelayout/filelayout.c`
- Purpose: main pNFS NFSv4.1 file-layout driver. It registers the layout driver, decodes layout segments, selects data servers, and routes read/write/commit traffic either to DSes or back to the MDS on failures.
- Important symbols: `filelayout_type`, `filelayout_alloc_lseg()/free_lseg()`, `filelayout_decode_layout()`, `filelayout_read_pagelist()`, `filelayout_write_pagelist()`, `filelayout_commit_pagelist()`, `filelayout_pg_test()`, `filelayout_async_handle_error()`.
- Layout semantics: computes DS offsets for sparse vs dense striping, validates stripe geometry/deviceid linkage, and stores per-layout commit metadata in `struct nfs4_filelayout`.
- I/O flow: `filelayout_pg_init_*()` acquires/refreshes layouts; `filelayout_read_pagelist()` and `filelayout_write_pagelist()` choose the DS and DS filehandle, adjust offsets, then issue async RPC via DS clients with custom `rpc_call_ops`.
- Error handling: `filelayout_async_handle_error()` classifies DS/session/layout/transport failures, scheduling session recovery, delaying retries, marking deviceids/layouts unusable, or forcing resend through the MDS with `NFS_IOHDR_REDO`.
- Commit handling: unstable DS writes trigger layoutcommit/commit-list plumbing through `filelayout_commit_ops`; commit buckets depend on stripe mode and selected DS index.
- Dependencies/integration: deep coupling with pNFS core (`pnfs_*`), NFSv4.1 session sequencing, DS client discovery, layout/deviceid caches, and generic NFS pageio/commit code.
- Risks/study notes: DS failover/reset-to-MDS behavior is the core subtlety. Follow `filelayout_write_done_cb()` plus `filelayout_async_handle_error()` to understand recovery policy.

## `sources/bpf-next/fs/nfs/filelayout/filelayout.h`
- Purpose: shared declarations for the pNFS file-layout driver and device helper.
- Important types/constants: `NFS4_PNFS_MAX_STRIPE_CNT`, `NFS4_PNFS_MAX_MULTI_CNT`, `enum stripetype4`, `struct nfs4_file_layout_dsaddr`, `struct nfs4_filelayout_segment`, `struct nfs4_filelayout`.
- Helper APIs: `FILELAYOUT_FROM_HDR()`, `FILELAYOUT_LSEG()`, `FILELAYOUT_DEVID_NODE()`, `filelayout_test_devid_invalid()`, plus declarations for DS selection/indexing/deviceid allocation helpers.
- Integration role: defines the ABI between `filelayout.c` and `filelayoutdev.c`, especially device-address ownership and segment geometry fields.
- Risks/study notes: array sizing is constrained deliberately to keep stripe index storage compact (`u8`), which shapes later validation logic in the decoder.

## `sources/bpf-next/fs/nfs/filelayout/filelayoutdev.c`
- Purpose: decodes GETDEVICEINFO payloads, manages file-layout deviceid objects, and maps logical stripes to concrete data servers and DS filehandles.
- Important symbols: `nfs4_fl_alloc_deviceid_node()`, `nfs4_fl_free_deviceid()`, `nfs4_fl_put_deviceid()`, `nfs4_fl_calc_j_index()`, `nfs4_fl_calc_ds_index()`, `nfs4_fl_select_ds_fh()`, `nfs4_fl_prepare_ds()`.
- Device decode path: parses stripe count, stripe indices, multipath lists, and DS addresses from XDR; validates limits against `NFS4_PNFS_MAX_*`; interns DS endpoints via `nfs4_pnfs_ds_add()`.
- DS selection: `nfs4_fl_calc_j_index()` computes the stripe slot for a file offset; `nfs4_fl_calc_ds_index()` maps it through decoded stripe indices; `nfs4_fl_select_ds_fh()` chooses the per-DS filehandle depending on sparse/dense layout rules.
- Connection handling: `nfs4_fl_prepare_ds()` lazily connects to DS clients, marks deviceids unavailable on connection failures, and returns `NULL` when the DS cannot be used.
- Configuration: module params `dataserver_timeo` and `dataserver_retrans` tune DS RPC retry timing/retransmission behavior.
- Risks/study notes: the decoder has several hard validation points because malformed layout/device info can otherwise lead to invalid stripe-to-DS indexing. This file pairs directly with `filelayout_check_deviceid()` in `filelayout.c`.

## `sources/bpf-next/fs/nfs/flexfilelayout/Makefile`
- Purpose: Kbuild glue for the pNFS flexfiles layout driver module.
- Important configuration: builds `nfs_layout_flexfiles.o` when `CONFIG_PNFS_FLEXFILE_LAYOUT` is enabled.
- Composition: links `flexfilelayout.o` and `flexfilelayoutdev.o`.
- Integration role: mirrors the file-layout Makefile, marking flexfiles as a separate optional pNFS layout driver build target.
- Study notes: only build wiring is visible here; implementation details are outside this work item.
