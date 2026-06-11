## `sources/bpf-next/fs/nfs/blocklayout/dev.c`
- Purpose: parses pNFS block-layout deviceid XDR, constructs `pnfs_block_dev` trees for simple/slice/concat/stripe/SCSI volumes, opens backing block devices, and manages SCSI persistent reservation registration.
- Important symbols: `nfs4_block_decode_volume()` decodes on-wire volume descriptors; `bl_parse_*()` materializes runtime devices; `bl_register_dev()` / `bl_unregister_dev()` recurse over composite trees; `bl_map_simple()`, `bl_map_concat()`, and `bl_map_stripe()` translate file offsets to block-device mappings.
- Dependencies: XDR helpers from `nfs_xdr.h`, block-device helpers (`bdev_file_open_by_dev`, `bdev_nr_bytes`, `file_bdev`), SCSI PR ops via `bd_disk->fops->pr_ops`, and blocklayout-local types/macros from `blocklayout.h`.
- Integration role: this is the bridge from server-provided layout metadata to actual Linux block devices used by the block-layout driver; `bl_alloc_deviceid_node()` is the top-level allocator that attaches the decoded tree to the NFS deviceid cache.
- Risks: `bl_alloc_deviceid_node()` trusts `nr_volumes` enough to allocate an array without an explicit upper bound check in this file; SCSI path resolution is distro-heuristic (`dm-uuid-mpath-0x`, `wwn-0x`, `nvme-eui.`); `bl_map_stripe()` assumes child mapping succeeds and does not check the child `map()` return value.
- Study notes: the last decoded volume (`nr_volumes - 1`) is treated as the root of the composed layout; composite nodes use `children[]` plus function-pointer dispatch in `dev->map`, while leaves hold `bdev_file` and optional PR key state.

## `sources/bpf-next/fs/nfs/blocklayout/extent_tree.c`
- Purpose: maintains read-only/read-write pNFS block extents in rbtrees, supports overlap-aware insertion/removal/splitting/merging, and encodes dirty extents for `LAYOUTCOMMIT`.
- Important symbols: `ext_tree_insert()`, `ext_tree_remove()`, `ext_tree_lookup()`, `ext_tree_mark_written()`, `ext_tree_prepare_commit()`, and `ext_tree_mark_committed()`; merge policy is centralized in `ext_can_merge()`.
- Dependencies: Linux rbtree/list primitives, NFS deviceid refcounting (`nfs4_get_deviceid`, `nfs4_put_deviceid_node`), XDR encoders, and `pnfs_block_layout` state such as `bl_ext_ro`, `bl_ext_rw`, `bl_ext_lock`, `bl_scsi_layout`, and `bl_lwb`.
- Integration role: this is the in-memory layout-state engine for block layouts, tracking what ranges are readable, writable, invalid, written, or being committed, and converting that state into layoutcommit payloads.
- Risks: mutation paths allocate with `GFP_ATOMIC` (`__ext_tree_remove()`, `ext_tree_split()`, split branch in `ext_tree_insert()`), so memory pressure can turn logical updates into failures; `ext_tree_lookup()` returns a shallow copy containing a raw `be_device` pointer with no extra refcount; `ext_tree_encode_commit()` can set `ret = -ENOSPC` before any extent is encoded, leaving `be_prev` potentially uninitialized when computing `lastbyte`.
- Study notes: RO and RW extents are kept in separate trees by state class; `EXTENT_WRITTEN` and `EXTENT_COMMITTING` are tag transitions on `PNFS_BLOCK_INVALID_DATA` extents rather than separate states.

## `sources/bpf-next/fs/nfs/blocklayout/rpc_pipefs.c`
- Purpose: implements the rpc_pipefs/userland upcall path used by block layout code to resolve a “simple” volume signature into a Linux `dev_t`.
- Important symbols: `bl_resolve_deviceid()` builds a `BL_DEVICE_MOUNT` message, queues it to `nn->bl_device_pipe`, sleeps for a downcall reply, and returns `MKDEV(reply->major, reply->minor)`; `bl_pipe_downcall()` stores the daemon reply and wakes waiters.
- Dependencies: per-net NFS state (`struct nfs_net`), rpc_pipefs APIs (`rpc_mkpipe_data`, `rpc_queue_upcall`, `rpc_pipefs_notifier_register`), and the blocklayout message structs from `blocklayout.h`.
- Integration role: `dev.c` calls `bl_resolve_deviceid()` when a device must be found from on-wire signatures instead of stable by-id SCSI names.
- Risks: `bl_resolve_deviceid()` serializes all requests with `nn->bl_mutex` and then sleeps with `schedule()` without a timeout in this file, so a missing or wedged userspace daemon can stall callers indefinitely; reply storage is a single shared `nn->bl_mount_reply`, so correctness depends on strict serialization.
- Study notes: pipe creation is per-network namespace, but mount/umount registration is also wired through the rpc_pipefs notifier so each mounted pipefs instance gets a `blocklayout` pipe entry.

## `sources/bpf-next/fs/nfs/cache_lib.c`
- Purpose: shared helper layer for NFS client caches, covering userspace cache upcalls, deferred-request lifetime management, and pipefs registration.
- Important symbols: `nfs_cache_upcall()` launches `nfs_cache_getent_prog`; `nfs_cache_defer_req_alloc()`, `nfs_cache_defer_req_put()`, and `nfs_cache_wait_for_upcall()` manage deferred cache misses; `nfs_cache_register_net()` / `nfs_cache_unregister_net()` bind a `cache_detail` into rpc_pipefs.
- Dependencies: `call_usermodehelper`, SUNRPC cache APIs, rpc_pipe_fs superblock lookup helpers, and net namespaces.
- Integration role: reusable infrastructure for individual NFS cache implementations that need a standard userspace helper and deferred retry path.
- Risks: `nfs_cache_upcall()` permanently disables further upcalls by zeroing `nfs_cache_getent_prog[0]` on `-ENOENT` or `-EACCES`; waits are bounded only by the module parameter `cache_getent_timeout`.
- Study notes: deferred requests are completion-based wrappers around `cache_req.defer`; revisit callback just completes and drops the reference.

## `sources/bpf-next/fs/nfs/cache_lib.h`
- Purpose: header for the cache helper layer, exposing the deferred-request wrapper and registration/upcall APIs.
- Important symbols: `struct nfs_cache_defer_req` embeds both `cache_req` and `cache_deferred_req` plus `completion` and `refcount`; exported prototypes cover upcall launch, defer allocation/free, wait, and per-sb/per-net registration.
- Dependencies: `completion`, SUNRPC cache interfaces, and `refcount_t`.
- Integration role: consumers implement cache-specific logic on top of this small generic defer/upcall contract.
- Risks: no policy lives here; callers must respect the refcount/completion contract or they will race/free incorrectly.
- Study notes: `NFS_DELEGATION_FLAG_TIME` is unrelated; this header is narrowly scoped to cache helpers.

## `sources/bpf-next/fs/nfs/callback.c`
- Purpose: sets up and tears down the NFSv4 callback RPC service, including per-minor-version service instances, per-net transports, backchannel hookup, and request authentication policy.
- Important symbols: `nfs_callback_up()` / `nfs_callback_down()` are the public lifecycle entry points; `nfs_callback_create_svc()` creates the `svc_serv`; `nfs_callback_up_net()` binds transports; `check_gss_callback_principal()` validates v4.0 GSS principals.
- Dependencies: SUNRPC service APIs, backchannel transport support (`bc_xprt.h`), per-net NFS state, and the callback XDR/service definitions declared in `callback.h`.
- Integration role: this is the server-side listener for NFSv4 callbacks delivered from the remote NFS server to the Linux client.
- Risks: service instances are global per minor version while user accounting is split across global `users` and per-net `cb_users[]`, so lifecycle correctness depends on careful pairing; authentication intentionally rejects most non-NULL auth except specific v4.0 cases and all v4.1+ GSS backchannel use.
- Study notes: v4.0 uses real listener sockets (`svc_xprt_create` for IPv4/IPv6), while v4.1+ may instead attach `svc_serv` to the session backchannel via `xprt->bc_serv`.

## `sources/bpf-next/fs/nfs/callback.h`
- Purpose: ABI-facing callback definitions: procedure numbers, buffer sizing, callback argument/result structs, and public callback entry points.
- Important symbols: `NFS4_CALLBACK`, `NFS4_CALLBACK_XDRSIZE`, `NFS4_CALLBACK_BUFSIZE`; `cb_process_state`; per-op structs such as `cb_sequenceargs`, `cb_layoutrecallargs`, `cb_devicenotifyargs`, `cb_notify_lock_args`; callback prototypes like `nfs4_callback_sequence()` and `nfs4_callback_recall()`.
- Dependencies: NFS core types (`nfs_fh`, `nfs4_stateid`, `pnfs_layout_range`, `nfs4_sessionid`) and SUNRPC service types.
- Integration role: shared contract between callback transport setup (`callback.c`), XDR marshal/unmarshal (`callback_xdr.c`), and semantic handlers (`callback_proc.c`).
- Risks: these structs mirror wire operations closely, so field interpretation must stay aligned with RFC semantics; concurrency limits are encoded as compile-time constants (`NFS41_BC_MIN_CALLBACKS`, `NFS41_BC_MAX_CALLBACKS`).
- Study notes: minor-version behavior is visible here: v4.0 uses `cb_ident`, while v4.1+ is session/slot based through `CB_SEQUENCE`.

## `sources/bpf-next/fs/nfs/callback_proc.c`
- Purpose: implements the semantic handlers for NFSv4 callback operations after XDR decode.
- Important symbols: `nfs4_callback_getattr()`, `nfs4_callback_recall()`, `nfs4_callback_layoutrecall()`, `nfs4_callback_devicenotify()`, `nfs4_callback_sequence()`, `nfs4_callback_recallany()`, `nfs4_callback_recallslot()`, and `nfs4_callback_notify_lock()`.
- Dependencies: delegation management, pNFS layout management, session/slot logic, state-manager scheduling, inode lookup helpers, and tracepoints from `nfs4trace.h`.
- Integration role: this is the policy layer for server-driven state changes: delegation recall, layout recall/device invalidation, backchannel sequencing, and lock notifications.
- Risks: callback sequencing is intentionally single-slot/single-outstanding and rejects cached replies; `nfs4_callback_sequence()` frees decoded referring-call lists on all paths, so callers must not retain them; pNFS recall paths rely heavily on RCU plus superblock active refs and return `DELAY` on transient availability issues.
- Study notes: `pnfs_check_callback_stateid()` enforces RFC5661 ordering rules, including `OLD_STATEID`, `BAD_STATEID`, and `DELAY` behavior when the client sees a suspicious sequence gap without matching referring calls.

## `sources/bpf-next/fs/nfs/callback_xdr.c`
- Purpose: decodes incoming NFSv4 callback COMPOUND requests, dispatches operations, and encodes per-op/compound replies.
- Important symbols: decoders (`decode_compound_hdr_arg()`, `decode_getattr_args()`, `decode_layoutrecall_args()`, `decode_cb_sequence_args()`), encoders (`encode_getattr_res()`, `encode_cb_sequence_res()`), dispatcher `process_op()`, and top-level `nfs4_callback_compound()`.
- Dependencies: XDR stream helpers, callback op table `callback_ops[]`, service procedure tables `nfs4_callback_procedures1[]`, and callback handlers from `callback_proc.c`.
- Integration role: this file is the wire-format boundary for callback RPCs; it translates between RPC/XDR frames and the internal callback handler interface.
- Risks: `decode_devicenotify_args()` appears to test `dev->cbd_layout_type == NOTIFY_DEVICEID4_CHANGE` when deciding whether to decode `cbd_immediate`, which does not match the earlier `cbd_notify_type` checks and is likely a logic bug; several decode paths allocate arrays from counts supplied on the wire, so malformed peers mainly rely on size/bounds checks in this file.
- Study notes: v4.1+ op ordering is enforced in `preprocess_nfs41_op()` (`CB_SEQUENCE` must be first); duplicate reply cache support is intentionally absent, and `NFS4ERR_RETRY_UNCACHED_REP` is converted into a deferred per-op failure via `cps->drc_status`.

## `sources/bpf-next/fs/nfs/client.c`
- Purpose: core NFS client/server object lifecycle: version registration, shared `nfs_client` matching/allocation, RPC client setup, server record creation/cloning, fsinfo probing, list registration, and `/proc` reporting.
- Important symbols: `find_nfs_version()`, `nfs_alloc_client()`, `nfs_get_client()`, `nfs_create_rpc_client()`, `nfs_init_server_rpcclient()`, `nfs_create_server()`, `nfs_clone_server()`, `nfs_alloc_server()`, `nfs_free_server()`, and `nfs_clients_init()/exit()`.
- Dependencies: SUNRPC transport/client layers, net namespaces, sysfs/procfs plumbing, lockd/NLM for v2/v3, optional pNFS/delegation/backchannel support under `CONFIG_NFS_V4`, and mount context structures.
- Integration role: this is the central constructor/destructor and sharing layer for nearly all NFS client-side state; many higher-level modules depend on the invariants it establishes for `nfs_client`, `nfs_server`, and their lists.
- Risks: `nfs_alloc_server()` allocates a sysfs ID with `ida_alloc()` and, if `nfs_alloc_iostats()` then fails, frees `server` without calling `ida_free()`, which looks like an ID leak; client matching/waiting is concurrency-heavy and depends on `cl_cons_state` barriers (`smp_wmb`, `smp_rmb`) for safe publication.
- Study notes: client sharing keys include RPC version ops, protocol, minorversion, DS-vs-normal role, full address set, and xprtsec policy; procfs output distinguishes shared clients (`servers`) from mounted superblocks (`volumes`).

## `sources/bpf-next/fs/nfs/delegation.c`
- Purpose: manages NFSv4 delegations over their full lifecycle: install, validate, reference, recall/return, revoke, reclaim after recovery, expiration testing, LRU pressure handling, and inode lookup by delegated filehandle.
- Important symbols: `nfs_inode_set_delegation()`, `nfs4_get_valid_delegation()`, `nfs4_have_delegation()`, `nfs4_inode_return_delegation()`, `nfs_async_inode_return_delegation()`, `nfs_expire_*()` helpers, `nfs_delegation_mark_reclaim()`, `nfs_reap_expired_delegations()`, and `nfs_delegation_find_inode()`.
- Dependencies: NFSv4 stateids, opens/locks, state manager scheduling, inode/superblock lifetime helpers, RCU, per-server delegation lists/hash tables, and credential management.
- Integration role: this is the client-side authority for delegated caching rights and their interaction with recalls, lease loss, and writeback/close behavior.
- Risks: concurrency is intricate, mixing RCU, `cl_lock`, `delegations_lock`, and per-delegation spinlocks; module parameter `delegation_watermark` influences hash sizing and LRU reclamation, and extreme values could stress assumptions in `nfs4_delegation_hash_alloc()`; several return/reclaim paths deliberately defer work to the state manager to avoid deadlocks.
- Study notes: active delegations live in both a per-server RCU list and a hash table keyed by filehandle; “referenced”, “returning”, “revoked”, “need reclaim”, and “test expired” are bitflags driving most transitions rather than separate objects.

## `sources/bpf-next/fs/nfs/delegation.h`
- Purpose: public delegation API and data structure definitions for NFSv4 delegation support.
- Important symbols: `struct nfs_delegation` fields (`stateid`, `type`, `pagemod_limit`, `change_attr`, `flags`, `refcount`, `entry`, `hash`); flag enum entries such as `NFS_DELEGATION_NEED_RECLAIM`, `NFS_DELEGATION_RETURNING`, and `NFS_DELEGATION_DELEGTIME`; exported helpers for return/reclaim/query paths.
- Dependencies: only active when `CONFIG_NFS_V4` is enabled for the main delegation struct/API; always-available inline wrappers route generic delegation checks through `NFS_PROTO(inode)->have_delegation`.
- Integration role: this header is the contract between delegation internals and the rest of the NFS client, including attribute-cache logic, close/writeback decisions, and recovery code.
- Risks: callers of the inline wrappers depend on protocol ops being correctly populated; many APIs return borrowed vs refcounted state differently, so misuse can easily become a lifetime bug.
- Study notes: `NFS_DELEGATION_FLAG_TIME` is a consumer-facing flag for “delegated timestamps” checks, distinct from the internal bit positions in `struct nfs_delegation.flags`.
