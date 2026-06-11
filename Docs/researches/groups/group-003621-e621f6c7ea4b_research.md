## `sources/bpf-next/fs/nfsd/nfsctl.c`
- Purpose: implements the control plane for in-kernel `nfsd`: the `nfsd` pseudo-filesystem, transaction-style writes/reads under that fs, proc export listing compatibility, generic netlink handlers, per-netns lifecycle, and module init/exit glue.
- Important symbols: `write_op[]` maps inode numbers to control handlers; `nfsctl_transaction_write/read()` provide `simple_transaction` semantics; `write_threads`, `write_pool_threads`, `write_versions`, `write_ports`, `write_maxblksize`, and v4-only time/grace/recovery handlers are the main admin entrypoints.
- Filesystem integration: `nfsd_fill_super()` creates files like `exports`, `threads`, `versions`, `portlist`, `max_block_size`, `clients/`; `nfsd_mkdir`, `_nfsd_symlink`, `nfsdfs_create_files`, `nfsd_client_mkdir/rmdir` support dynamic debug/client directories referenced elsewhere by `struct nfsdfs_client`.
- Netlink integration: `nfsd_nl_*_set/get_doit` exposes thread counts, protocol versions, listeners, pool mode, and live RPC status. `nfsd_nl_rpc_status_get_dumpit()` walks `sv_pools[*].sp_all_threads` under RCU and uses `rq_status_counter` acquire/recheck logic to avoid torn request snapshots.
- Per-netns lifecycle: `nfsd_net_init()` initializes export/idmap/stat/state support, version bitmaps, lease defaults, counters, siphash seed, and localio lists; `nfsd_net_exit()` frees sensitive FH key material and tears down export/idmap/proc state; `nfsd_net_ops` registers this as a pernet subsystem.
- Concurrency/configuration: most mutable server state is serialized by `nfsd_mutex`; several setters reject changes while `nn->nfsd_serv` or active threads exist (`-EBUSY`). Behavior is heavily gated by `CONFIG_NFSD_V4`, `CONFIG_NFSD_LEGACY_CLIENT_TRACKING`, `CONFIG_PROC_FS`, `CONFIG_SUNRPC_GSS`, `CONFIG_NFS_LOCALIO`.
- Risks: many user-facing controls parse ad hoc text (`qword_get`, `get_int`, `sscanf`), so malformed input handling and newline requirements matter; listener replacement logic in `nfsd_nl_listener_set_doit()` is careful but complex; write handlers often depend on server-down preconditions that callers must respect.
- Study notes: this file is the best map of externally visible management knobs. Follow calls into `nfsd_svc`, `nfsd_vers`, `svc_xprt_*`, `nfsd4_*`, and `netns.h` to understand how admin commands affect runtime server objects.

## `sources/bpf-next/fs/nfsd/nfsd.h`
- Purpose: central public header for the `fs/nfsd` subtree; declares server-wide constants, exported entrypoints, version/state helpers, debug hooks, and a large block of pre-encoded NFS/NFSv4 error/status definitions.
- Important symbols: version bounds `NFSD_MINVERS..NFSD_MAXVERS`, `NFSD_SUPPORTED_MINOR_VERSION`, `NFSD_MAX_OPS_PER_COMPOUND`, `struct nfsd_genl_rqstp`, `struct nfsdfs_client`, and service control APIs such as `nfsd_svc`, `nfsd_set_nrthreads`, `nfsd_create_serv`, `nfsd_destroy_serv`.
- Version/config handling: `nfsd_support_version`, `nfsd_vers`, `nfsd_minorversion`, `nfsd_reset_versions` are the control surface used by `nfsctl.c` and `nfssvc.c`. Many functions have `#ifdef CONFIG_NFSD_V4` or similar stubs to keep non-v4 builds linkable.
- NFSv4 protocol metadata: defines supported attribute bitmasks (`NFSD4_*_SUPPORTED_ATTRS_WORD*`, writable masks, exclusive-create masks), helpers like `nfsd4_set_netaddr`, `bmval_is_subset`, and `nfsd_attrs_supported`.
- Error model: the long `nfserr_*` macro block canonicalizes host-side code to on-wire big-endian protocol status values, including internal-only enumerated values like `NFSERR_EOF`, `NFSERR_REPLAY_ME`, and `NFSERR_SYMLINK_NOT_DIR`.
- Dependencies: pulls in kernel NFS protocol headers, sunrpc service transport headers, `export.h`, `netns.h`, and `stats.h`; this header is a hub between dispatch, filehandle, state, and admin code.
- Risks: because it mixes declarations, inline helpers, and protocol constants, changes here ripple widely across ABI-visible behavior; attribute masks and error mappings are especially protocol-sensitive.
- Study notes: use this as the index for the subsystem. If a symbol in these files is not locally defined, it is often declared here with the relevant config contract visible.

## `sources/bpf-next/fs/nfsd/nfsfh.c`
- Purpose: core filehandle verification/composition logic. It translates opaque on-wire filehandles into exports and dentries, enforces access/security checks, composes reply filehandles, and manages pre/post-op attribute capture.
- Important symbols: `nfsd_set_fh_dentry()`, `__fh_verify()`, `fh_verify()`, `fh_verify_local()`, `fh_compose()`, `fh_update()`, `fh_getattr()`, `fh_put()`, and `nfsd4_change_attribute()`.
- Security/integrity: `nfsd_setuser_and_check_port()` enforces secure-port and user credential setup; `check_pseudo_root()` constrains v4 pseudoroot exports; `fh_append_mac()` / `fh_verify_mac()` optionally sign/verify filehandles with per-netns `fh_key` via siphash when `NFSEXP_SIGN_FH` is enabled.
- Export/fs decoding path: `nfsd_set_fh_dentry()` parses `knfsd_fh`, finds the export with `rqst_exp_find`, optionally overrides creds for `NOSUBTREECHECK`, verifies FH MAC, and calls `exportfs_decode_fh_raw`; stale/badhandle conditions are traced and normalized carefully.
- Filehandle composition: `set_version_and_fsid_type()` chooses handle format based on reference FH/export flags/UUID/device requirements; `_fh_update()` encodes per-file FIDs via `exportfs_encode_fh`; `mk_fsid`/`key_len` from `nfsfh.h` define layout.
- Attribute handling: `fh_getattr()` requests richer statx data for regular files and NFSv4 FHs; `fh_fill_pre_attrs`, `fh_fill_post_attrs`, `fh_fill_both_attrs` support v3 WCC and v4 change attribute reporting.
- Risks: correctness depends on subtle interactions between export flags (`NFSEXP_NOSUBTREECHECK`, `NFSEXP_V4ROOT`, `NFSEXP_SIGN_FH`), transport security, and filesystem export ops. The MAC covers raw FH bytes only after composition; size bookkeeping must remain exact.
- Study notes: this is the main bridge from protocol objects to VFS objects. Pair it with `nfsfh.h`, export lookup code, and VFS operation wrappers to trace any request from wire FH to actual inode access.

## `sources/bpf-next/fs/nfsd/nfsfh.h`
- Purpose: defines the on-wire/internal filehandle layout and the `svc_fh` container used throughout knfsd, plus inline helpers for initialization, matching, FSID encoding, write access, hashing, and attribute bookkeeping.
- Important symbols: `struct knfsd_fh`, `struct svc_fh`, FSID enums (`FSID_DEV`, `FSID_NUM`, etc.), `mk_fsid()`, `key_len()`, `fh_init()`, `fh_match()`, `fh_fsid_match()`, `fh_want_write()`, `fh_drop_write()`, `knfsd_fh_hash()`.
- Layout details: first four bytes of `fh_raw` encode `fh_version`, deprecated `fh_auth_type`, `fh_fsid_type`, and filesystem-specific `fh_fileid_type`; remaining bytes contain variable-length FSID and file ID payload. The code explicitly treats fields as host-endian even when contents may be opaque/network-ordered.
- Runtime role: `svc_fh` extends raw FH data with validated `dentry`, `svc_export`, WCC/change-attr state, remount/write protection flags, and per-request behavior bits (`fh_no_wcc`, `fh_no_atomic_attr`, `fh_use_wgather`, `fh_64bit_cookies`).
- Dependencies: includes `exportfs`, `iversion`, NFS protocol headers, and `export.h`; declarations here are consumed heavily by `nfsfh.c`, protocol XDR code, and VFS wrappers.
- Risks: `mk_fsid()` and `key_len()` define protocol-visible binary layouts; any change is wire-format sensitive. The UUID/inode encodings use raw casts/memcpy and assume kernel-side alignment/endianness conventions accepted by existing clients.
- Study notes: read this before `nfsfh.c`. It tells you exactly what pieces `fh_compose()` and `nfsd_set_fh_dentry()` are building and parsing.

## `sources/bpf-next/fs/nfsd/nfsproc.c`
- Purpose: implements the NFSv2 procedure table and per-procedure handlers, translating decoded RPC arguments into VFS-layer helpers and shaping NFSv2-specific semantics/status mapping.
- Important symbols: `nfsd_map_status()` downgrades richer internal/NFSv3+/v4 errors to v2-compatible ones; handlers include `nfsd_proc_getattr`, `setattr`, `lookup`, `read`, `write`, `create`, `remove`, `rename`, `link`, `symlink`, `mkdir`, `rmdir`, `readdir`, `statfs`; `nfsd_procedures2[]` registers decode/encode/release/cache policies.
- Integration role: handlers rely on shared helpers such as `fh_verify`, `fh_getattr`, `nfsd_lookup`, `nfsd_read`, `nfsd_write`, `nfsd_create`, `nfsd_unlink`, `nfsd_rename`, `nfsd_readdir`; this file mostly adapts protocol quirks rather than doing filesystem work directly.
- Protocol quirks: `SETATTR` includes legacy “touch”-style timestamp heuristics; `CREATE` overloads regular file/device/fifo semantics and reuses `ATTR_SIZE` as encoded device info; `READ`/`WRITE` set `RQ_DROPME` on `nfserr_jukebox`; `READDIR` encodes cookies after entry emission.
- Caching/ABI relevance: `svc_procedure` entries specify cacheability (`RC_NOCACHE`, `RC_REPLBUFF`, `RC_REPLSTAT`) and `pc_xdrressize` estimates, which feed the duplicate reply cache and RPC layer sizing behavior.
- Risks: NFSv2 semantics are intentionally lossy versus newer protocols, so status remapping and create/setattr edge cases are easy regression points. Several handlers require careful `fh_put()` ownership discipline across success/error paths.
- Study notes: this is the clearest example of the old-version dispatch style. Compare its procedure table with `nfsxdr.c` to see end-to-end v2 request flow.

## `sources/bpf-next/fs/nfsd/nfssvc.c`
- Purpose: central runtime/service management for knfsd. It defines supported RPC programs/versions, server startup/shutdown, thread pool scaling, per-netns bring-up, notifier integration, request dispatch, and trivial void XDR helpers.
- Important symbols: global `nfsd_programs[]`, `nfsd_version[]`, `nfsd_mutex`, `nfsd_support_version`, `nfsd_vers`, `nfsd_minorversion`, `nfsd_create_serv`, `nfsd_destroy_serv`, `nfsd_svc`, `nfsd_set_nrthreads`, `nfsd_dispatch`, and the worker thread function `nfsd()`.
- Startup/shutdown model: `nfsd_create_serv()` allocates/binds `svc_serv`, initializes per-netns refcounting and write verifier, and registers address notifiers; `nfsd_startup_net()` starts lockd, file cache, reply cache, and v4 state only after listeners exist; `nfsd_destroy_serv()` tears everything down in reverse.
- Threading: `nfsd_set_nrthreads()` applies pool thread counts with global cap `NFSD_MAXSERVS`; `nfsd()` dynamically kills/spawns threads on `svc_recv()` timeout/`-EBUSY`, using `sp_nrthrmin/max` and `nfsd_mutex`; `nfsd_th_cnt` backs stats/proc output.
- Request dispatch: `nfsd_dispatch()` decodes arguments, publishes stable request state via `rq_status_counter`, integrates the duplicate reply cache (`nfsd_cache_lookup/update`), invokes the procedure handler, encodes replies, and decides reply vs drop behavior.
- Network integration: IPv4/IPv6 address-down notifiers call `svc_age_temp_xprts_now()` to age transports when local addresses vanish. This is protected by `nfsd_notifier_lock` and tied to `nfsd_notifier_refcount`.
- Risks: lifecycle is layered and stateful; failures in partial startup paths must unwind generic and per-netns resources correctly. `nfsd_dispatch()` is performance-critical and concurrency-sensitive because netlink RPC-status dumping reads live `rqstp` fields using the published counters.
- Study notes: this is the runtime spine of the subsystem. If tracing how control operations from `nfsctl.c` affect running service threads and listeners, start here.

## `sources/bpf-next/fs/nfsd/nfsxdr.c`
- Purpose: NFSv2 XDR codec implementation for knfsd. It decodes RPC arguments into internal structs and encodes NFSv2 replies, attributes, directory entries, filehandles, and payload-backed results.
- Important symbols: `svcxdr_decode_fhandle`, `svcxdr_encode_fattr`, `svcxdr_decode_sattr`, `nfssvc_decode_*` argument decoders, `nfssvc_encode_*` result encoders, `nfssvc_encode_entry`, `nfssvc_encode_nfscookie`, and release helpers for FH-owning responses.
- ABI relevance: this file directly defines wire-format behavior for NFSv2. `nfs_ftypes[]` maps Unix mode classes to protocol file types; `svcxdr_encode_fattr()` computes protocol-visible `fsid`, truncates symlink sizes to `NFS_MAXPATHLEN`, and uses `lease_get_mtime()` for encoded mtime.
- Decode behavior: validates names (`0 < len <= NFS_MAXNAMLEN`, no `'\0'` or `'/'`), parses legacy `sattr` fields with special handling for “set time to now” Sun convention, bounds write payloads by `NFS_MAXDATA`, and stores opaque write/read segments in XDR subsegments/pages instead of copying.
- Encode behavior: READ/READLINK/READDIR responses encode page-backed payloads via `svcxdr_encode_opaque_pages` and call `svc_encode_result_payload()` so the RPC layer tracks payload length separately from head iovec length.
- Dependencies: uses `vfs.h`, `xdr.h`, `auth.h`, and helpers from `nfsd.h`/`nfsfh.h`; response structures and procedure table hookups live in other files.
- Risks: this is strict protocol code, so field sizing/order and legacy compatibility rules are brittle. The filesystem-id selection inside `svcxdr_encode_fattr()` depends on `fsid_source(fhp)`, so filehandle/export configuration leaks into wire-visible stat data.
- Study notes: pair this with `nfsproc.c`. `nfsproc.c` chooses operations; `nfsxdr.c` shows exactly how v2 callers see arguments/results on the wire.

## `sources/bpf-next/fs/nfsd/pnfs.h`
- Purpose: declarations for pNFS/NFSv4 layout support. It defines layout operation callbacks, device-id mapping structures, and public entrypoints used when layout state is enabled.
- Important symbols: `struct nfsd4_layout_ops` with operation hooks for `getdeviceinfo`, `layoutget`, `layoutcommit`, and client fencing; `struct nfsd4_deviceid_map`; exported tables like `nfsd4_layout_ops[]` and layout-type-specific ops (`bl_layout_ops`, `scsi_layout_ops`, `ff_layout_ops`) under config guards.
- Integration role: ties NFSv4 state handling (`state.h`) to pNFS-specific XDR (`xdr4.h`) and export/superblock operations. Entry points like `nfsd4_preprocess_layout_stateid`, `nfsd4_insert_layout`, `nfsd4_return_*_layouts`, and `nfsd4_set_deviceid` are the handoff points from compound operation processing.
- Configuration: split between `CONFIG_NFSD_V4` for type/prototype visibility and `CONFIG_NFSD_PNFS` for runtime helpers. Non-pNFS builds receive no-op stubs for setup/teardown and layout-return helpers.
- Risks: only interfaces are visible here, but they are highly stateful and callback-heavy. Layout fencing/backoff (`MAX_FENCE_DELAY`) suggests retry behavior that can materially affect client-visible failover and recall semantics.
- Study notes: this header is small but important for boundaries. Use it to identify where generic NFSv4 state code hands off to layout-type-specific implementations.

## `sources/bpf-next/fs/nfsd/state.h`
- Purpose: primary type/ABI header for NFSv4 state management. It defines client IDs, state IDs, callbacks, sessions, delegations, open/lock owners, replay caches, layout state, blocked locks, and public state-management entrypoints.
- Important symbols: `stateid_t`, `struct nfs4_stid`, `struct nfs4_client`, `struct nfs4_delegation`, `struct nfs4_session`, `struct nfs4_ol_stateid`, `struct nfs4_layout_stateid`, `struct nfs4_replay`, and callback wrapper `struct nfsd4_callback`.
- Data model: nearly every long-lived v4 object is refcounted and linked into per-client/per-file lists or IDRs/XArrays. Comments describe lifetime rules in detail, especially for delegations, sessions, replay buffers, and courtesy/expirable clients.
- Integration role: consumed across `nfsctl.c`, `nfssvc.c`, pNFS code, and v4 compound/state implementations. Exposed APIs include stateid lookup/preprocessing, reclaim tracking, callback scheduling, revocation/copy cancellation, and grace-period management.
- Configuration: `CONFIG_NFSD_V4` controls the real state/callback APIs; pNFS-related members and helpers are additionally guarded by `CONFIG_NFSD_PNFS` or layout-specific configs like `CONFIG_NFSD_SCSILAYOUT`.
- Risks: this is concurrency-dense. Multiple locks protect different state classes (`cl_lock`, `deleg_lock`, `ls_lock`, `st_mutex`), and comments explicitly document which protects which fields. Replay buffer sizing (`NFSD4_REPLAY_ISIZE`) is a notable memory/behavior tradeoff.
- Study notes: treat this as the schema for all v4 stateful behavior. The comments are unusually valuable: they explain reference ownership, failure/replay expectations, and why certain limits exist.

## `sources/bpf-next/fs/nfsd/stats.c`
- Purpose: implements `/proc/net/rpc/nfsd` reporting for knfsd statistics using `seq_file`.
- Important symbols: `nfsd_show()` formats reply-cache, stale-FH, IO, thread-count, deprecated placeholder lines, generic RPC stats, and v4 per-op counters; `DEFINE_PROC_SHOW_ATTRIBUTE(nfsd)` creates proc ops; `nfsd_proc_stat_init/shutdown()` register/unregister the proc entry through sunrpc helpers.
- Integration role: reads per-netns counters from `struct nfsd_net` via `net_generic(net, nfsd_net_id)` and `percpu_counter_sum_positive()`. Thread count comes from global `nfsd_th_cnt`, while RPC stats come from `svc_seq_show()`.
- ABI/user-visible behavior: proc output format is textual and stable-looking, including deliberately retained deprecated fields (`fh` extras, thread histogram, `ra`) for compatibility.
- Configuration: `CONFIG_NFSD_V4` adds `proc4ops` and `wdeleg_getattr` lines.
- Risks: proc formats are de facto user ABI; even deprecated zeros likely cannot change freely. The mixture of per-net and global thread counters means consumers should not assume all fields are namespace-local.
- Study notes: useful when correlating runtime behavior with counters updated in `stats.h` and request paths in dispatch/VFS code.

## `sources/bpf-next/fs/nfsd/stats.h`
- Purpose: inline counter update helpers for knfsd statistics plus proc registration prototypes.
- Important symbols: helpers such as `nfsd_stats_rc_hits_inc`, `nfsd_stats_rc_misses_inc`, `nfsd_stats_fh_stale_inc`, `nfsd_stats_io_read_add`, `nfsd_stats_io_write_add`, `nfsd_stats_payload_misses_inc`, `nfsd_stats_drc_mem_usage_add/sub`, and v4-only `nfsd_stats_wdeleg_getattr_inc`.
- Integration role: wraps `percpu_counter_*` operations on `nn->counter[...]` and, for some IO/FH metrics, also updates per-export stats via `exp->ex_stats->counter[...]`.
- Dependencies: relies on `uapi/linux/nfsd/stats.h` for enum indices and on `struct nfsd_net` / `struct svc_export` definitions pulled indirectly from other headers.
- Risks: these helpers encode the intended aggregation model; forgetting the paired export-level increment would silently skew per-export observability while namespace totals still look correct.
- Study notes: small but useful for tracing where counters seen in `stats.c` are bumped in request-handling or cache code.

## `sources/bpf-next/fs/nfsd/trace.c`
- Purpose: instantiates the tracepoint definitions declared in `trace.h` by defining `CREATE_TRACE_POINTS` before including that header.
- Integration role: required one-time compilation unit pattern for Linux tracepoints; all `trace_nfsd_*` calls in the other files depend on this object to emit actual tracepoint metadata/code.
- Dependencies: entirely driven by the unseen `trace.h`; no local logic beyond the tracepoint instantiation contract.
- Risks: minimal locally, but build correctness depends on exactly one TU defining `CREATE_TRACE_POINTS` for the trace header.
- Study notes: not behavior-rich, but important when searching for where NFSD tracepoints become linkable kernel instrumentation.
