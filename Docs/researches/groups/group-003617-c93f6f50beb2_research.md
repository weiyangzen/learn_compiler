## `sources/bpf-next/fs/nfsd/export.c`
- Purpose: implements knfsd export management and lookup. It maintains two sunrpc cache-backed maps: `svc_export` for client+path export records and `svc_expkey` for client+fsid-to-path resolution, plus parsing/show logic for userspace-fed cache entries.
- Important symbols: `svc_expkey_cache_template` and `svc_export_cache_template` define cache behavior; `expkey_parse()` and `svc_export_parse()` decode mountd/cache messages; `check_export()` enforces exportability constraints; `rqst_exp_get_by_name()`, `rqst_exp_find()`, `exp_rootfh()`, and `exp_pseudoroot()` are the main lookup/filehandle entry points.
- Dependencies/configuration: heavily depends on sunrpc cache helpers (`sunrpc_cache_lookup_rcu`, `cache_check`, `cache_flush`, `cache_register_net`), path/inode helpers (`kern_path`, `path_equal`, `exportfs_may_export`), auth domains, and NFSv4-only optional parsing under `CONFIG_NFSD_V4` (`fsloc_parse`, `secinfo_parse`). Export stats use `percpu_counter`.
- Integration role: this is the bridge between userland export configuration and runtime request authorization. Request paths and fsids resolve through these caches before filehandle verification and access checks elsewhere in nfsd.
- Security/behavior risks: parsing is permissive for unknown trailing tokens in `svc_export_parse()`, by design, so compatibility is favored over strict rejection. Access decisions combine transport security (`check_xprtsec_policy`) and auth flavor checks (`check_security_flavor`); mistakes here are protocol-visible. Lifetime is subtle: export/expkey release is deferred via `queue_rcu_work`, and shutdown relies on `rcu_barrier()` plus `flush_workqueue()`.
- Study notes: track the two-stage lookup path: fsid -> `svc_expkey` -> path -> `svc_export`. Also note `exp_parent()`/`rqst_exp_parent()` walking up dentries for subtree exports, and `svc_export_show()` doubling as both `/exports` and `/export_stats` formatter based on file name.

## `sources/bpf-next/fs/nfsd/export.h`
- Purpose: public header for nfsd export state, export cache objects, fs-locations metadata, per-export stats, and access-check APIs.
- Important symbols: `struct svc_export`, `struct svc_expkey`, `struct nfsd4_fs_locations`, `struct exp_flavor_info`, `struct export_stats`; helpers `exp_put()` and `exp_get()` wrap cache refcounting.
- Dependencies/configuration: pulls in sunrpc cache, percpu counters, workqueues, `uapi/linux/nfsd/export.h`, and `linux/nfs4.h`. `EX_UUID_LEN`, `MAX_FS_LOCATIONS`, and `MAX_SECINFO_LIST` shape ABI-visible parsing/formatting in `export.c`.
- Integration role: shared contract between export management, filehandle verification, request dispatch, and NFSv4 security flavor handling.
- Risks/study notes: `svc_export` mixes cache object state, transport security policy, layout/device mapping, and stats, so callers must respect `cd` ownership and deferred release rules. `svc_expkey.ek_fsid[6]` implies fixed maximum encoded fsid footprint; pair this with `key_len(fsidtype)` usage in `export.c`.

## `sources/bpf-next/fs/nfsd/filecache.c`
- Purpose: implements the NFSD open-file cache, including lookup/acquire APIs, GC-vs-non-GC lifetimes, inode-triggered invalidation, and cache/shrinker statistics.
- Important symbols: `struct nfsd_file` objects are allocated by `nfsd_file_alloc()` and acquired via `nfsd_file_do_acquire()` behind wrappers like `nfsd_file_acquire_gc()`, `nfsd_file_acquire()`, `nfsd_file_acquire_local()`, and `nfsd_file_acquire_dir()`. `nfsd_file_gc()`, `nfsd_file_lru_cb()`, and `nfsd_file_lru_scan()` drive eviction.
- Dependencies/configuration: uses `rhltable` keyed by inode pointer, `list_lru`, shrinker API, fsnotify marks, lease notifier callbacks, RCU, per-cpu stats, and optional `CONFIG_NFS_LOCALIO` invalidation during purge. It also depends on `fh_verify`, `nfsd_open_verified`, and `nfsd_open_break_lease` from the VFS-facing layer.
- Integration role: central performance path for READ/WRITE/COMMIT and local I/O. It reuses open state across RPCs, handles stale/open races, and coordinates with export flush/shutdown through `nfsd_file_cache_purge()`.
- Risks: concurrency is complex. `NFSD_FILE_PENDING`, `NFSD_FILE_HASHED`, LRU references, and refcounts must stay consistent or waiters can observe partially constructed entries. Invalidation is best-effort for GC entries only; non-GC callers own exact lifetime themselves. `nf_inode` is explicitly non-owning, so dereference bugs would be fatal.
- Study notes: the acquire path is worth reading end-to-end: verify FH, RCU lookup, optimistic allocate/insert, open, optional fsnotify mark attach, optional LRU add, then wake pending waiters. Also note separate delayed disposal queues per net namespace via `struct nfsd_fcache_disposal`.

## `sources/bpf-next/fs/nfsd/filecache.h`
- Purpose: declares the filecache data structures, bit flags, and exported APIs used across nfsd.
- Important symbols: `struct nfsd_file_mark` wraps a shared inode `fsnotify_mark`; `struct nfsd_file` holds hashed open-state, refcount, permissions mask, GC/LRU links, and direct-I/O alignment data. Flag bits `NFSD_FILE_HASHED`, `PENDING`, `REFERENCED`, `GC`, `RECENT` define the state machine.
- Dependencies/configuration: requires fsnotify backend types; exposed APIs align with RPC use (`nfsd_file_acquire*`) and localio (`nfsd_file_put_local`, `nfsd_file_file`).
- Integration role: shared interface between RPC procedures, VFS helpers, local I/O support, and per-net disposal processing in `netns.h`.
- Risks/study notes: comments matter here; they explain why `nfsd_file_mark` keeps a second refcount apart from fsnotify’s own, and why `nf_inode` cannot be treated as a referenced inode pointer.

## `sources/bpf-next/fs/nfsd/flexfilelayout.c`
- Purpose: provides a minimal pNFS flex-files layout implementation where the metadata server and data server are effectively the same endpoint/storage.
- Important symbols: `nfsd4_ff_proc_layoutget()` builds `pnfs_ff_layout`; `nfsd4_ff_proc_getdeviceinfo()` builds `pnfs_ff_device_addr`; `ff_layout_ops` registers the layout callbacks.
- Dependencies/configuration: depends on flexfile XDR encoders from `flexfilelayoutxdr.h`, pNFS helpers like `nfsd4_set_deviceid()`, and RPC socket address formatting via `rpc_ntop()`. No conditional compilation appears in this file.
- Integration role: plugs into the pNFS layout-ops table, allowing NFSv4.1+ clients to receive layout/deviceinfo blobs for flex-files.
- Risks: behavior is intentionally simplified. `layoutget` forces `FF_FLAGS_NO_LAYOUTCOMMIT`, `NO_IO_THRU_MDS`, and `NO_READ_IO`, so it is not a general flex-files server. The READ layout case deliberately perturbs `uid` (`inode->i_uid + 1`) to prevent write permissions, which is protocol-visible and easy to miss in review.
- Study notes: this code is mostly control-plane packaging; actual wire format is in `flexfilelayoutxdr.c`.

## `sources/bpf-next/fs/nfsd/flexfilelayoutxdr.c`
- Purpose: encodes flex-files `LAYOUTGET` and `GETDEVICEINFO` responses into XDR.
- Important symbols: `nfsd4_ff_encode_layoutget()` serializes `pnfs_ff_layout`; `nfsd4_ff_encode_getdeviceinfo()` serializes `pnfs_ff_device_addr`. Local `struct ff_idmap` holds decimal UID/GID strings for wire encoding.
- Dependencies/configuration: depends on generic XDR stream helpers, `svcxdr_encode_deviceid4`, and kernel uid/gid conversion helpers. It uses exact protocol field ordering and length precomputation.
- Integration role: wire-format backend for `ff_layout_ops`; `flexfilelayout.c` populates the structs, this file turns them into NFSv4.1 flex-files payloads.
- Risks: the encoding path is length-sensitive and fails with `nfserr_toosmall` or `nfserr_resource` if reservation fails. UID/GID are stringified, unlike generic NFSv4 owner encoding, so interoperability assumptions are narrower and intentional.
- Study notes: verify the precomputed `len`, `mirror_len`, `ds_len`, and opaque lengths against RFC layout definitions if debugging client decode issues.

## `sources/bpf-next/fs/nfsd/flexfilelayoutxdr.h`
- Purpose: defines the flex-files layout/deviceinfo payload structs and encoder prototypes.
- Important symbols: flag constants `FF_FLAGS_NO_LAYOUTCOMMIT`, `FF_FLAGS_NO_IO_THRU_MDS`, `FF_FLAGS_NO_READ_IO`; `struct pnfs_ff_netaddr`, `pnfs_ff_device_addr`, and `pnfs_ff_layout`.
- Dependencies/configuration: includes `linux/inet.h` for `INET6_ADDRSTRLEN` and `xdr4.h` for NFSv4/XDR types. `FF_NETID_LEN` and `FF_ADDR_LEN` bound encoded transport address strings.
- Integration role: shared schema between pNFS layout construction and XDR emission.
- Risks/study notes: `struct nfs_fh fh` is embedded directly in `pnfs_ff_layout`, so encoder logic must respect its variable `size` field when constructing the opaque handle.

## `sources/bpf-next/fs/nfsd/idmap.h`
- Purpose: declares nfsd ID-mapping init/shutdown and user/group name translation APIs used by NFSv4 ACL/owner encoding paths.
- Important symbols: `nfsd_idmap_init()`, `nfsd_idmap_shutdown()`, `nfsd_map_name_to_uid()`, `nfsd_map_name_to_gid()`, `nfsd4_encode_user()`, `nfsd4_encode_group()`.
- Dependencies/configuration: under `CONFIG_NFSD_V4`, init/shutdown are real; otherwise inline stubs return success/do nothing. Depends on `linux/nfs_idmap.h` and RPC service types.
- Integration role: header-level seam between core nfsd and the name<->id mapping subsystem.
- Risks/study notes: only declarations are visible here, but the conditional stubs show that non-v4 builds compile out the stateful idmap subsystem cleanly.

## `sources/bpf-next/fs/nfsd/localio.c`
- Purpose: supports “LOCALIO”, allowing local NFS clients to bypass the network stack and resolve NFS filehandles directly to `nfsd_file` objects.
- Important symbols: `nfsd_open_local_fh()` is the core bridge from `nfs_fh` to `nfsd_file`; `nfsd_localio_ops_init()` installs `nfsd_localio_ops` into global `nfs_to`. The file also defines a hidden RPC program with `LOCALIOPROC_UUID_IS_LOCAL`.
- Dependencies/configuration: depends on `nfsd_file_acquire_local()`, `svcauth_map_clnt_to_svc_cred_local()`, `nfsd_net_try_get()/put()`, and `nfs_uuid_is_local()`. It uses RCU and cmpxchg to cache a per-caller `nfsd_file`.
- Integration role: cross-subsystem glue between nfsd, local NFS client code, and the hidden localio RPC service used for locality checks and direct file access.
- Risks: the comment explicitly warns about security implications since this path bypasses connection-based authorization and reaches across net/filesystem namespaces. Lifetime handling is delicate: both net and file references are manipulated around the `pnf` cache slot, with retry logic if another thread wins installation.
- Study notes: there are two separate concerns here: the filehandle-to-file fast path and the UUID locality RPC mini-protocol.

## `sources/bpf-next/fs/nfsd/lockd.c`
- Purpose: supplies the binding layer that lets lockd/NLM open and close NFSD-backed files without a hard dependency on client code.
- Important symbols: `nlm_fopen()` converts an NLM filehandle to `svc_fh`, applies relaxed NLM-specific access flags, and calls `nfsd_open()`; `nfsd_lockd_init()`/`shutdown()` publish `nfsd_nlm_ops`.
- Dependencies/configuration: depends on `<linux/lockd/bind.h>`, `nfsd_open()`, and `fh_*` helpers. Uses `NFSD_MAY_NLM`, `NFSD_MAY_OWNER_OVERRIDE`, and `NFSD_MAY_BYPASS_GSS`.
- Integration role: adapter from lockd’s generic `nlmsvc_binding` hooks to the nfsd open path.
- Risks/study notes: error translation is policy-heavy. `nfserr_jukebox` becomes `-EWOULDBLOCK` to trigger client retry when delegations conflict, while most other NFS errors collapse to `-ENOLCK`.

## `sources/bpf-next/fs/nfsd/netlink.c`
- Purpose: auto-generated generic-netlink family definition for nfsd control operations.
- Important symbols: attribute policies like `nfsd_sock_nl_policy` and `nfsd_version_nl_policy`; split-op table `nfsd_nl_ops`; exported family object `nfsd_nl_family`.
- Dependencies/configuration: generated from `Documentation/netlink/specs/nfsd.yaml`; relies on `uapi/linux/nfsd_netlink.h` enums and on doit/dumpit handlers declared elsewhere.
- Integration role: exposes an admin/control plane for RPC status, thread counts, protocol version settings, listener sockets, and pool mode.
- Risks: because this is generated glue, manual edits are not durable. Policy arrays define ABI validation, so mismatches with handler expectations elsewhere would be hard-to-debug userspace breakage.
- Study notes: this file contains no business logic; it is mainly schema and dispatch registration.

## `sources/bpf-next/fs/nfsd/netlink.h`
- Purpose: generated declarations for the nfsd generic-netlink family and its handlers.
- Important symbols: `extern` declarations for shared policy arrays, all `nfsd_nl_*_doit/dumpit` handler prototypes, and `nfsd_nl_family`.
- Dependencies/configuration: tied directly to the same YAML/UAPI source as `netlink.c`.
- Integration role: header contract for the implementation files that provide the actual netlink handlers.
- Risks/study notes: `_LINUX_NFSD_GEN_H` naming reflects generated code, not the hand-written nfsd header style.

## `sources/bpf-next/fs/nfsd/netns.h`
- Purpose: defines the per-network-namespace `struct nfsd_net`, which aggregates most runtime nfsd state.
- Important symbols: export caches (`svc_expkey_cache`, `svc_export_cache`), idmap caches, NFSv4 client/session tables, duplicate reply cache fields, per-net stats counters, localio client tracking, filecache disposal queue, and write verifier state. `nfsd_netns_ready(nn)` is a quick initialization guard.
- Dependencies/configuration: pulls in networking, locking, NFSv4, percpu counter/refcount, siphash, and sunrpc stats types. Several fields are conditional on `CONFIG_NFS_LOCALIO`.
- Integration role: this is the core state container passed implicitly through `net_generic(net, nfsd_net_id)` across export management, filecache, reply cache, NFSv4 state, and admin plumbing.
- Risks: this struct is large and synchronization-dense; comments identify different protection domains (`client_mutex`, `deleg_lock`, `blocked_locks_lock`, `writeverf_lock`). Misunderstanding which lock owns which field would cause subtle cross-feature bugs.
- Study notes: for this subset, pay special attention to members referenced by other visible files: export caches, `fcache_disposal`, `local_clients`, `fh_key`, and counters.

## `sources/bpf-next/fs/nfsd/nfs2acl.c`
- Purpose: implements the NFSACL version 2 side protocol for GETACL/SETACL/GETATTR/ACCESS.
- Important symbols: RPC handlers `nfsacld_proc_getacl()`, `setacl()`, `getattr()`, `access()`; decode/encode helpers; `nfsd_acl_procedures2` service table and `nfsd_acl_version2`.
- Dependencies/configuration: depends on POSIX ACL helpers, `fh_verify`, `fh_getattr`, `nfsd_access`, and ACL XDR helpers like `nfs_stream_decode_acl()` / `nfs_stream_encode_acl()`.
- Integration role: adds the auxiliary NFSACL RPC program for v2 clients, parallel to core NFS procedures.
- Risks: mask validation differs from v3 semantics here: invalid GETACL masks return `nfserr_io`, not `nfserr_inval`. ACL lifetime is manual; handlers rely on release hooks to drop `posix_acl` refs and `svc_fh`.
- Study notes: compare this file with `nfs3acl.c`; they are structurally similar but have slightly different status codes and response formatting.

## `sources/bpf-next/fs/nfsd/nfs3acl.c`
- Purpose: implements the NFSACL version 3 side protocol for GETACL and SETACL.
- Important symbols: `nfsd3_proc_getacl()`, `nfsd3_proc_setacl()`, XDR decode/encode helpers, procedure table `nfsd_acl_procedures3`, and version descriptor `nfsd_acl_version3`.
- Dependencies/configuration: same ACL/VFS dependencies as `nfs2acl.c`, but uses NFSv3 filehandle/XDR helpers (`svcxdr_decode_nfs_fh3`, `svcxdr_encode_post_op_attr` style encoding).
- Integration role: auxiliary ACL program for NFSv3 clients, complementing the main `nfs3proc.c` service table.
- Risks: unlike the v2 handler, `setacl` does not fetch post-set attrs itself; encoding returns post-op attrs from the stored fh state. Invalid masks are rejected during decode and return generic XDR failure rather than reaching the procedure.
- Study notes: there is no ACCESS/GETATTR subprogram here; v3 ACL RPC is smaller than the v2 variant in this tree.

## `sources/bpf-next/fs/nfsd/nfs3proc.c`
- Purpose: dispatch-layer implementation of core NFSv3 procedures, translating RPC arguments into VFS/nfsd operations and assembling response state.
- Important symbols: `nfsd3_map_status()` rewrites internal/server-specific errors to NFSv3-visible ones; handlers cover all major ops (`getattr`, `setattr`, `lookup`, `read`, `write`, `create`, `mkdir`, `symlink`, `mknod`, `remove`, `rename`, `readdir`, `fsinfo`, `commit`, etc.); `nfsd_procedures3` and `nfsd_version3` register the RPC program.
- Dependencies/configuration: depends on `xdr3.h`, VFS-facing helpers (`nfsd_lookup`, `nfsd_create`, `nfsd_unlink`, `nfsd_readdir`, `nfsd_commit`), filecache (`nfsd_file_acquire_gc` for COMMIT), tracepoints, and filesystem magic constants for FSINFO/PATHCONF quirks.
- Integration role: main NFSv3 server front-end. It is above XDR decode/encode and below the VFS helper layer.
- Risks: many handlers cap payloads against `svc_max_payload()` and `rq_res.buflen`; wire-visible truncation and offset bounds checking live here. `nfsd3_create_file()` contains the exclusive-create verifier logic and must preserve stateless semantics correctly. READDIRPLUS explicitly rejects exports with `NFSEXP_NOREADDIRPLUS`.
- Study notes: follow three recurring patterns: copy/init filehandles, call a lower-level `nfsd_*` helper, then map status via `nfsd3_map_status()`. `COMMIT` is notable for using the filecache rather than a plain fh path.

## `sources/bpf-next/fs/nfsd/nfs3xdr.c`
- Purpose: provides NFSv3 XDR decode/encode support, including filehandles, attrs, procedure arguments/results, and READDIR/READDIRPLUS entry formatting.
- Important symbols: decoders like `svcxdr_decode_nfs_fh3()`, `svcxdr_decode_sattr3()`, and all `nfs3svc_decode_*`; encoders like `svcxdr_encode_fattr3()`, `svcxdr_encode_post_op_attr()`, `svcxdr_encode_wcc_data()`, and all `nfs3svc_encode_*`; directory entry encoders `nfs3svc_encode_entry3()` / `entryplus3()`.
- Dependencies/configuration: relies on XDR stream primitives, `fh_getattr`, `lease_get_mtime`, namespace-aware UID/GID conversion, and export metadata (`fh_export->ex_fsid`, `ex_uuid`) when deriving the NFSv3 `fsid`.
- Integration role: protocol-marshalling layer beneath `nfs3proc.c`. It is responsible for exact NFSv3 wire layout and response page accounting.
- Risks: this is length- and buffer-sensitive code. READ/READLINK/READDIR encode directly into page-backed response buffers; failure paths must roll back `dirlist.len` and cookie state correctly. `compose_entry_fh()` for READDIRPLUS walks dentries and refuses mountpoints, which affects visibility of entries with handles/attrs.
- Study notes: `svcxdr_encode_post_op_attr()` and `svcxdr_encode_wcc_data()` are core primitives reused across many procedures. Also note how `fsid_source(fhp)` decides whether NFSv3 reports numeric fsid, UUID-derived fsid, or device number.

## `sources/bpf-next/fs/nfsd/nfs4acl.c`
- Purpose: converts between POSIX ACLs and NFSv4 ACLs, and serializes/deserializes special NFSv4 ACE “who” values.
- Important symbols: `nfsd4_get_nfs4_acl()` builds an NFSv4 ACL from inode/default POSIX ACLs; `nfs4_acl_nfsv4_to_posix()` performs the reverse via `posix_acl_state`; `nfsd4_acl_to_attr()` integrates conversion into setattr-style attribute application; helpers include `mask_from_posix()`, `low_mode_from_nfs4()`, `sort_pacl()`, `nfs4_acl_bytes()`, `nfs4_acl_get_whotype()`, and `nfs4_acl_write_who()`.
- Dependencies/configuration: depends on POSIX ACL APIs, NFSv4 ACE constants, `kuid_t/kgid_t`, and VFS attribute structures. No visible compile-time ifdefs here.
- Integration role: translation layer between NFSv4 ACL protocol semantics and local POSIX ACL storage, used during GETATTR/SETATTR-style ACL operations.
- Risks: semantics are intentionally lossy/pessimistic in places. The reverse conversion coalesces ALLOW/DENY state into POSIX mode-like permissions, which cannot represent arbitrary NFSv4 ACLs. Default/inheritable ACE handling is tricky; the code copies missing owner/group/other ACEs from the effective set to avoid nonsensical all-deny default ACLs.
- Study notes: this file is algorithmic. The two big flows are POSIX->NFSv4 (`_posix_to_nfsv4_one`) and NFSv4->POSIX (`process_one_v4_ace` plus `posix_state_to_acl`). The sort helpers exist only because `posix_acl_valid()` requires ordered USER/GROUP entries.
