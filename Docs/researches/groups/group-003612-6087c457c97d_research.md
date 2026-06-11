## `sources/bpf-next/fs/nfs/nfs42proc.c`
Purpose: client-side NFSv4.2 procedure layer. It wraps RPC setup, stateid selection, retry/error handling, inode/cache updates, and capability downgrades for `ALLOCATE`, `DEALLOCATE`, `ZERO_RANGE`, `COPY`, `OFFLOAD_*`, `COPY_NOTIFY`, `SEEK`, `LAYOUTSTATS`, `LAYOUTERROR`, `CLONE`, and xattr ops.

Important symbols/configuration:
- `_nfs42_proc_fallocate` / `nfs42_proc_allocate` / `deallocate` / `zero_range` gate on `NFS_CAP_*`, set RW stateids, call `nfs4_call_sync`, and update inode/page cache.
- `_nfs42_proc_copy`, `nfs42_proc_copy`, `handle_async_copy`, `process_copy_commit`, `nfs42_copy_dest_done` implement copy offload, including async callback state tracking and commit verifier checks.
- `nfs42_do_offload_cancel_async`, `nfs42_proc_offload_status`, `nfs42_proc_copy_notify` are the async-copy support path.
- `nfs42_proc_llseek` maps `SEEK_HOLE`/`SEEK_DATA` to NFS `SEEK`.
- `nfs42_proc_layoutstats_generic` and `nfs42_proc_layouterror` submit async RPC tasks with custom `rpc_call_ops`.
- xattr frontends `_nfs42_proc_{get,set,list,remove}xattr` marshal pages, update inode attrs, and feed the xattr cache via `nfs4_xattr_cache_add`.

Dependencies:
- Core NFSv4 state/session helpers from `nfs4_fs.h` and related code: `nfs4_set_rw_stateid`, `nfs4_handle_exception`, `nfs4_call_sync`, `nfs4_proc_commit`, sequence helpers.
- Page-cache/inode helpers from generic NFS code: `nfs_sync_inode`, `truncate_pagecache_range`, `nfs_post_op_update_inode*`, `nfs_truncate_last_folio`.
- XDR/RPC procedure tables via `nfs4_procedures[]`.
- Xattr caching from `nfs42xattr.c`.

Integration role: this is the operational bridge between VFS-facing NFSv4.2 features and wire-level XDR code. `nfs4file.c` calls into copy/clone/fallocate/seek paths here; `nfs4client.c` indirectly constrains xattr payload sizing that these functions use.

Risks:
- Retry logic is subtle: many paths translate server errors (`-ENOTSUPP`, `-NFS4ERR_*`) into Linux errno while also mutating capability bits.
- Async copy lifetime is delicate: linked list membership spans destination and possibly source client lists, plus callback completion and timeout polling.
- Cache invalidation is easy to get wrong; several paths manually punch page cache and update inode validity flags.
- Xattr paths allocate page arrays and cache data even for size probes; size/accounting mismatches would be costly.

Study notes: follow one op end-to-end with `nfs42_proc_copy` plus corresponding XDR in `nfs42xdr.c`; that shows the common sequence/stateid/retry pattern used throughout the file.

## `sources/bpf-next/fs/nfs/nfs42xattr.c`
Purpose: per-inode client-side cache for NFSv4.2 user xattrs and `listxattr` results, with memory reclaim via shrinkers.

Important symbols/configuration:
- `struct nfs4_xattr_cache` owns hash buckets, LRU hooks, `listxattr` special entry, and inode association.
- `struct nfs4_xattr_entry` stores name/value, inline-or-external value layout, kref, LRU membership, and bucket backpointer.
- `nfs4_xattr_get_cache`, `nfs4_xattr_discard_cache`, `nfs4_xattr_cache_unlink` control cache lifecycle and invalidation.
- `nfs4_xattr_cache_{add,get,remove,set_list,list,zap}` are the public API.
- Three shrinkers: cache objects, small entries, large entries; large entries are identified by `NFS4_XATTR_ENTRY_EXTVAL`.

Dependencies:
- NFS inode private state (`NFS_I(inode)->xattr_cache`, `cache_validity`).
- Generic kernel infra: `kref`, `list_lru`, `shrinker`, `jhash`, `kvmalloc`, spinlocks.
- Public declarations are exposed through `nfs4_fs.h`.

Integration role: `nfs42proc.c` populates or invalidates this cache after successful RPCs; inode eviction or invalidation paths can zap it. It avoids repeated GETXATTR/LISTXATTR RPCs and amortizes common query-allocate-retrieve flows.

Risks:
- Concurrency is the core complexity: bucket locks, `inode->i_lock`, `listxattr_lock`, and LRU callbacks intentionally invert lock order in shrinkers and rely on `trylock`.
- The `ERR_PTR(-ESTALE)` sentinel on `listxattr` is a non-obvious “draining” marker; misuse would corrupt cache replacement.
- Entry refcount/LRU removal rules are strict; shrinker code drops two refs for isolated entries by design.

Study notes: the best reading path is `nfs4_xattr_cache_add` -> `nfs4_xattr_get_cache` -> `nfs4_xattr_hash_add`, then compare to the shrinker isolate/free path to understand lifetime guarantees.

## `sources/bpf-next/fs/nfs/nfs42xdr.c`
Purpose: NFSv4.2 wire-format definitions and encode/decode routines for the operations used by `nfs42proc.c`. Despite the `.c` suffix, it is structured like an include-time implementation unit guarded by `__LINUX_FS_NFS_NFS4_2XDR_H`.

Important symbols/configuration:
- Size macros such as `encode_copy_maxsz`, `NFS4_enc_*_sz`, `decode_*_maxsz`; these size compound RPC buffers.
- Exported overhead constants `nfs42_maxsetxattr_overhead`, `nfs42_maxgetxattr_overhead`, `nfs42_maxlistxattrs_overhead`; `nfs4client.c` uses them to clamp negotiated xattr sizes.
- Encoders/decoders for major v4.2 ops: `encode_copy`, `decode_copy`, `encode_listxattrs`, `decode_listxattrs`, `encode_clone`, `decode_getxattr`, etc.
- `decode_read_plus` and segment helpers implement `READ_PLUS` sparse-data decoding.

Dependencies:
- `nfs42.h` type definitions.
- Common NFSv4 XDR helpers: compound header encoding, `encode_putfh`, `decode_sequence`, `xdr_stream_*`, page-reply setup.
- Kernel xattr constants (`XATTR_NAME_MAX`, `XATTR_LIST_MAX`) and RPC size constants.

Integration role: this file defines the ABI-facing on-the-wire contract for the NFSv4.2 client. Procedure implementations in `nfs42proc.c` depend on these layouts matching server expectations exactly.

Risks:
- Size calculations are correctness-critical; underestimation can corrupt RPC assembly, overestimation wastes negotiated channel room.
- Reply-page decoding must match the exact server payload layout, especially for `GETXATTR`, `LISTXATTRS`, and `READ_PLUS`.
- `LISTXATTRS` has several special errno translations (`-ETOOSMALL` -> `-ERANGE`, `-ENODATA` -> empty success), which are easy to miss when reasoning about user-visible behavior.

Study notes: read this together with the matching proc wrapper. The most instructive pairs are `nfs42_proc_copy`/`nfs4_xdr_enc_copy`/`nfs4_xdr_dec_copy` and the xattr paths.

## `sources/bpf-next/fs/nfs/nfs4_fs.h`
Purpose: central NFSv4 header for client state, minor-version configuration, procedure declarations, stateid helpers, and optional NFSv4.2 xattr-cache interfaces.

Important symbols/configuration:
- Minor-version bounds are compile-time gated by `CONFIG_NFS_V4_0` and `CONFIG_NFS_V4_2` via `NFS4_MIN_MINOR_VERSION` and `NFS4_MAX_MINOR_VERSION`.
- Core state structures: `nfs4_state_owner`, `nfs4_state`, `nfs4_lock_state`, `nfs4_exception`.
- Dispatch/vtable types: `nfs4_minor_version_ops`, `nfs4_sequence_slot_ops`, recovery/maintenance/migration ops.
- Inline stateid helpers: `nfs4_stateid_copy`, `match`, `match_other`, `is_newer`, `is_next`, `seqid_inc`.
- Conditional `CONFIG_NFS_V4_2` exports for xattr cache init/teardown and overhead constants.

Dependencies:
- Linux VFS/RPC types plus many NFS internal structs only forward-declared here.
- Used by essentially every NFSv4 source file in this subset.

Integration role: this header is the shared contract for the NFSv4 client implementation. `nfs42proc.c`, `nfs4client.c`, `nfs4file.c`, and idmapping all depend on its state model and exported helpers.

Risks:
- Many invariants are only implicit in field names/comments, especially around open/lock state, recovery flags, and retry semantics.
- Feature guards change API surface; callers must compile cleanly with or without `CONFIG_NFS_V4_2`.
- Inline stateid comparison helpers encode protocol sequencing assumptions; misuse can cause stale/bad-stateid handling bugs.

Study notes: use this as the map before reading implementation files. The `nfs4_exception` and `nfs4_state` definitions explain most retry and stateid flows elsewhere.

## `sources/bpf-next/fs/nfs/nfs4client.c`
Purpose: NFSv4 client object lifecycle and transport/session setup, including callback identifiers, DS client management for pNFS, session trunking checks, server creation, referral server creation, and server migration/update.

Important symbols/configuration:
- `nfs4_alloc_client`, `nfs4_init_client`, `nfs41_init_client`, `nfs41_shutdown_client`, `nfs4_free_client` manage client lifetime.
- DS helpers: `nfs4_find_or_create_ds_client`, `nfs4_set_ds_client`, `nfs4_shutdown_ds_clients`.
- Callback lookup helpers: `nfs_get_cb_ident_idr`, `nfs4_find_client_ident`, `nfs4_find_client_sessionid`.
- Session/client matching and trunking: `nfs4_match_client`, `nfs41_walk_client_list`, `nfs4_detect_session_trunking`, `nfs4_add_trunk`.
- Server setup: `nfs4_create_server`, `nfs4_create_referral_server`, `nfs4_update_server`, `nfs4_server_common_setup`.
- Negotiated xattr sizing: `nfs4_session_limit_xasize` subtracts `nfs42_max*overhead` from session limits.

Dependencies:
- NFSv4 session/callback/idmap/pNFS infrastructure.
- RPC client/transport creation and switching.
- `nfs4_fs.h` minor-version ops table and xattr overhead exports.

Integration role: this is the construction and reconfiguration layer beneath higher-level NFSv4 operations. It determines negotiated capabilities, callback readiness, DS transport availability, and xattr size limits that later operations rely on.

Risks:
- Many lifetime transitions are stateful and multi-step; partial initialization and error unwinding must stay aligned.
- Trunking and client matching are correctness-sensitive because they decide when two transports share client identity/session semantics.
- DS client auth flavor cloning must stay consistent with the MDS auth flavor.

Study notes: the server-setup path is `nfs4_create_server` -> `nfs4_init_server` -> `nfs4_set_client` -> `nfs4_server_common_setup`. For v4.2 xattrs, `nfs4_session_limit_xasize` is the key cross-file hook.

## `sources/bpf-next/fs/nfs/nfs4file.c`
Purpose: NFSv4 file operations table and VFS-facing file helpers, including v4.2 copy/seek/fallocate/clone plumbing and SSC registration.

Important symbols/configuration:
- `nfs4_file_open` handles cached-positive-dentry reopen with `open_context` setup and stale-dentry fallback via `-EOPENSTALE`.
- `nfs4_file_flush` coordinates writeback and delegation-aware close semantics.
- Under `CONFIG_NFS_V4_2`:
  - `nfs4_copy_file_range` / `__nfs4_copy_file_range` prefer server-side copy and fall back to `splice_copy_file_range`.
  - `nfs4_file_llseek` prefers NFS `SEEK_HOLE`/`SEEK_DATA` via `nfs42_proc_llseek`.
  - `nfs42_fallocate` maps VFS fallocate modes to `allocate`, `deallocate`, `zero_range`.
  - `nfs42_remap_file_range` uses `nfs42_proc_clone`.
  - `__nfs42_ssc_open` / `__nfs42_ssc_close` and register/unregister helpers expose server-side copy client ops.
- `nfs4_file_operations` is the VFS integration point.

Dependencies:
- Generic NFS file ops and open-context helpers.
- NFSv4.2 procedure layer in `nfs42proc.c`.
- NFS server-side copy common hooks via `nfs42_ssc_register`.

Integration role: this file is where VFS operations become NFSv4 or NFSv4.2 RPC-backed behavior. It is the main caller of copy/clone/seek/fallocate procedures in this subset.

Risks:
- Copy path contains nuanced fallback rules: same-server requirement, inter-server `COPY_NOTIFY`, sync/asynchronous threshold based on `rsize`, retry on `-EAGAIN`.
- SSC pseudo-open fabricates open state from server-provided stateid; that path is easy to misuse if state invariants change.
- Clone path has alignment constraints from `clone_blksize` and explicit page-cache truncation requirements.

Study notes: start with `nfs4_file_operations`, then follow each v4.2 function into `nfs42proc.c`.

## `sources/bpf-next/fs/nfs/nfs4getroot.c`
Purpose: small helper to fetch and validate the server root filehandle during server setup.

Important symbols/configuration:
- `nfs4_get_rootfh` allocates `nfs_fattr`, calls `nfs4_proc_get_rootfh`, verifies that the returned object is a directory, and copies `fsid` into `server->fsid`.

Dependencies:
- `nfs4_proc_get_rootfh` RPC implementation declared in `nfs4_fs.h`.
- `nfs_alloc_fattr` / `nfs_free_fattr`.

Integration role: used by `nfs4client.c` during `nfs4_server_common_setup` before capability probing and mount insertion.

Risks:
- Very small surface, but correctness matters because a non-directory root or wrong FSID poisons the rest of server setup.
- Error path relies on `fattr` allocation succeeding before validation can happen.

Study notes: this is a clean example of how higher-level setup code wraps one protocol call with minimal validation.

## `sources/bpf-next/fs/nfs/nfs4idmap.c`
Purpose: NFSv4 UID/GID <-> owner/group name mapping, including modern keyring-based lookup and legacy rpc_pipe upcall fallback.

Important symbols/configuration:
- Public mapping helpers: `nfs_map_name_to_uid`, `nfs_map_group_to_gid`, `nfs_map_uid_to_name`, `nfs_map_gid_to_group`, `nfs_map_string_to_numeric`.
- `nfs_fattr_init_names`, `nfs_fattr_free_names`, `nfs_fattr_map_and_free_names` tie owner/group strings in `nfs_fattr` to numeric IDs.
- Global key infrastructure: `key_type_id_resolver`, `key_type_id_resolver_legacy`, `id_resolver_cache`.
- Per-client state: `struct idmap`, created by `nfs_idmap_new` and destroyed by `nfs_idmap_delete`.
- Legacy path uses `rpc_pipe` and `idmap_msg` transport with `nfs_idmap_legacy_upcall`, `idmap_pipe_downcall`, and request-key completion.

Dependencies:
- Linux keyring/request-key subsystem.
- RPC pipe filesystem.
- User namespaces; `idmap_userns()` decides mapping context.
- Tracing hooks `trace_nfs4_map_*`.

Integration role: `nfs4client.c` creates/deletes the per-client idmap during client setup/teardown. Attribute decode paths elsewhere can store owner/group strings in `nfs_fattr` and resolve them through this module.

Risks:
- Two lookup paths coexist: direct `id_resolver` keys and legacy pipe upcalls. Fallback behavior and auth key completion are subtle.
- User namespace correctness matters for `make_kuid`/`make_kgid` and munged reverse mapping.
- The legacy pipe path allows only one outstanding upcall per `idmap` (`idmap_upcall_data`), enforced manually.

Study notes: focus on the modern path first: `nfs_idmap_request_key` -> `nfs_idmap_get_key` -> public mapping helper. Then read the legacy pipe path as a compatibility layer.

## `sources/bpf-next/fs/nfs/nfs4idmap.h`
Purpose: public header for the NFSv4 idmapping module.

Important symbols/configuration:
- Lifecycle API: `nfs_idmap_init`, `nfs_idmap_quit`, `nfs_idmap_new`, `nfs_idmap_delete`.
- `nfs_fattr_*` helpers for owner/group string handling.
- Mapping API for both directions and numeric fast-path helper `nfs_map_string_to_numeric`.
- `extern unsigned int nfs_idmap_cache_timeout`.

Dependencies:
- Minimal by design: forward declarations keep it independent of larger NFS headers.
- Includes `uapi/linux/nfs_idmap.h` for message formats/constants.

Integration role: shared interface between idmap implementation and other NFSv4 code that needs owner/group name handling.

Risks:
- Small file, but its forward-declaration style means callers must include other headers for full struct definitions where needed.
- Cache-timeout extern implies behavior may be tuned elsewhere, not here.

Study notes: use this as the API summary for `nfs4idmap.c`; almost all behavior is implemented there.

## `sources/bpf-next/fs/nfs/nfs4namespace.c`
Purpose: NFSv4 namespace/referral handling: pathname conversion, security negotiation on `WRONGSEC`, referral following, and transport replacement for migration.

Important symbols/configuration:
- Path helpers: `nfs4_pathname_len`, `nfs4_pathname_string`, `nfs_path_component`, `nfs4_path`.
- Validation: `nfs4_validate_fspath` checks that server-reported `fs_root` prefixes the current path.
- Name/address resolution: `nfs_parse_server_name` tries `rpc_pton`, universal address parsing, then DNS.
- Security negotiation: `nfs_find_best_sec`, `nfs4_negotiate_security`.
- Referral flow: `try_location`, `nfs_follow_referral`, `nfs_do_refmount`, `nfs4_submount`.
- Migration flow: `nfs4_try_replacing_one_location`, `nfs4_replace_transport`.

Dependencies:
- NFS mount context/state from `internal.h` and `nfs4_fs.h`.
- RPC address and auth helpers.
- `nfs4_proc_fs_locations`, `nfs4_proc_secinfo`, `nfs4_update_server`.

Integration role: this file handles namespace indirection and server movement, bridging protocol-level fs_locations/secinfo results into new mount contexts or transport changes.

Risks:
- Path-prefix validation is security-sensitive; incorrect normalization would make referrals unsafe.
- Multi-server location iteration mixes hostname parsing, address resolution, and mount retries.
- Security flavor negotiation clones RPC clients and must verify usable credentials, not just flavor support.

Study notes: the referral path is `nfs4_submount` -> `nfs_do_refmount` -> `nfs_follow_referral` -> `try_location`. The migration path is separate and ends in `nfs4_update_server`.
