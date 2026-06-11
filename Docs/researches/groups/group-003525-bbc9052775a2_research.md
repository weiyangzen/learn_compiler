## `sources/bpf-next/fs/afs/internal.h`
- Purpose: central private header for the AFS client; defines the core object model, state machines, inline helpers, tracing/assertion hooks, and almost all cross-file function prototypes.
- Important symbols/configuration: `struct afs_net`, `afs_cell`, `afs_server`, `afs_volume`, `afs_vnode`, `afs_operation`, `afs_call`, `afs_vl_cursor`; enums for call state, vnode lock state, RO replication, flock emulation; inline helpers for cache invalidation, callback promise management, dentry versioning, call state transitions, and `afs_make_op_call()`.
- Dependencies: heavy kernel integration with VFS, netfs/fscache, RxRPC, keyrings, workqueues, RCU, procfs, DNS resolver, timers, and socket APIs; also includes protocol-facing headers `afs.h` and `afs_vl.h`.
- Integration role: this is the contract surface tying mount/context setup, VL lookup, fileserver rotation, RxRPC transport, vnode validation, callback handling, locking, and `/proc` plumbing into one subsystem.
- Risks: many objects use mixed lifetime schemes (`refcount`, `atomic active`, RCU, workqueues, timers); numerous bitflags and state transitions are coupled across files; flexible arrays plus `__counted_by` depend on correct allocation sizes; inline state mutation on callbacks and server rotation is easy to misuse.
- Study notes: start from `afs_operation` + `afs_call` to understand RPC flow, then `afs_volume`/`afs_server_list` for server selection, then `afs_vnode` + callback fields for coherency.

## `sources/bpf-next/fs/afs/main.c`
- Purpose: module entry/exit and per-network-namespace bootstrap for the AFS client.
- Important symbols/configuration: module params `debug` and `rootcell`; global workqueues `afs_wq`, `afs_async_calls`, `afs_lock_manager`; architecture-specific `afs_init_sysname`; `afs_net_init()`/`afs_net_exit()` and `late_initcall(afs_init)`.
- Dependencies: `internal.h` plus procfs, random UUID generation, pernet registration, socket init, cell DB init, and filesystem registration.
- Integration role: creates namespace-local `struct afs_net`, seeds sysname substitution, brings up `/proc`, cell state, RxRPC socket transport, and globally registers the `afs` filesystem.
- Risks: init/unwind order is delicate; namespace teardown must stop probing, purge cells, wait for server destruction, close sockets, and only then free RCU data like `address_prefs`.
- Study notes: read together with `super.c` and `rxrpc.c`; this file shows subsystem construction order and what global resources exist before mounts begin.

## `sources/bpf-next/fs/afs/misc.c`
- Purpose: maps remote AFS/YFS/VL/RXKAD/RXGK abort codes to Linux errno and implements subsystem-specific error prioritisation.
- Important symbols/configuration: `afs_abort_to_error()` and `afs_prioritise_error()`; recognizes legacy VICE codes, VL server codes, UAE codes, Rx security failures, and protocol opcode errors.
- Dependencies: `afs_fs.h` for V* constants and `protocol_uae.h` for UAE constants; some conditionals depend on optional RXGK macros.
- Integration role: used by higher-level retry/rotation logic to normalize server aborts into local policy decisions.
- Risks: semantic collapse is intentional but lossy; multiple different remote causes map to the same errno, so callers that need richer behavior must also preserve `abort_code`.
- Study notes: pair this with `rotate.c` because rotation decisions often key off raw abort codes before or alongside normalized errno.

## `sources/bpf-next/fs/afs/mntpt.c`
- Purpose: handles AFS mountpoints and automount behavior for pseudo-directories and AFS special symlinks.
- Important symbols/configuration: `afs_mntpt_set_params()`, `afs_mntpt_do_automount()`, `afs_d_automount()`, expiry timer state `afs_vfsmounts` and `afs_mntpt_expiry_timeout`, inode/file ops for mountpoint inodes.
- Dependencies: VFS mount APIs, `fs_context`, symlink reading via `afs_get_link()`, cell lookup via `afs_lookup_cell()`, and global workqueue `afs_wq`.
- Integration role: converts mountpoint dentries into submount `fs_context` parameters, preserving source namespace/cell/volume semantics and scheduling mount expiry management.
- Risks: pseudo-dir naming conventions (`.` prefix, `root.cell`) and special-symlink parsing are strict; backup-volume cross-mounting is blocked; timer/workqueue cleanup depends on `super.c` calling `afs_mntpt_kill_timer()`.
- Study notes: this is the user-visible path from pathname traversal to nested AFS mounts; follow `afs_mntpt_set_params()` carefully.

## `sources/bpf-next/fs/afs/proc.c`
- Purpose: implements `/proc/net/afs` inspection and limited control surfaces.
- Important symbols/configuration: seqfile views for `cells`, `servers`, `sysname`, `stats`, per-cell `vlservers` and `volumes`, single views for `rootcell` and `addr_prefs`; write handlers `afs_proc_cells_write()`, `afs_proc_rootcell_write()`, `afs_proc_sysname_write()`.
- Dependencies: procfs helpers, seqfile network wrappers, RCU traversal of cell/server lists, address preference storage, and cell lookup/init paths.
- Integration role: operational observability and runtime configuration for preloading cells, setting workstation cell, sysname substitution, and address preference updates.
- Risks: write paths parse ad hoc text commands; visibility often depends on RCU snapshots and can race with live updates; `sysname` replacement must avoid recursion and invalid path components.
- Study notes: useful for understanding live in-memory topology because it prints cell state, VL state, fileserver probe results, and per-net statistics directly from internal objects.

## `sources/bpf-next/fs/afs/protocol_afs.h`
- Purpose: small protocol constants header for AFS3 fileserver capabilities.
- Important symbols/configuration: `AFSCAPABILITIESMAX` and capability bits like `AFS3_VICED_CAPABILITY_ERRORTRANS`, `64BITFILES`, `WRITELOCKACL`, `SANEACLS`.
- Dependencies: none beyond consumers that parse capability replies.
- Integration role: capability negotiation constants used when probing or interpreting fileserver support.
- Risks: this header is minimal; behavior depends on callers correctly interpreting deprecated or advisory flags.
- Study notes: compare with `protocol_yfs.h` capability bits to see overlap between AFS and YFS server feature detection.

## `sources/bpf-next/fs/afs/protocol_uae.h`
- Purpose: defines the Universal AFS Error code namespace.
- Important symbols/configuration: large enum of UAE-prefixed constants spanning traditional Unix errno semantics plus networking/storage cases.
- Dependencies: consumed by `misc.c` and likely RPC unmarshalling code elsewhere.
- Integration role: canonical remote error namespace that newer servers can return instead of older VICE-specific abort codes.
- Risks: only a subset is translated in the visible code; unsupported UAE values will fall back through generic error handling elsewhere.
- Study notes: primarily a lookup table; use it to decode raw abort values seen in traces or `/proc` diagnostics.

## `sources/bpf-next/fs/afs/protocol_yfs.h`
- Purpose: YFS-specific protocol constants and wire-format structures.
- Important symbols/configuration: YFS service IDs, CM and FS opcodes, `yfs_xdr_u64`, `yfs_xdr_vnode`, `yfs_xdr_YFSFid`, status/volsync/callback/store status structs, lock-type enum, and YFS capability bits; helpers `xdr_to_u64()` / `u64_to_xdr()`.
- Dependencies: networking byte-order helpers and consumers in YFS client paths.
- Integration role: ABI surface for marshalling/unmarshalling YFS RPCs and service upgrade/probing decisions.
- Risks: wire structs are `__packed`; callers must preserve layout and endian conversions exactly; YFS and AFS capability bits overlap but are not interchangeable at the service-ID layer.
- Study notes: read with `rxrpc.c` and any YFS RPC issuers; this file captures the on-wire contract rather than policy.

## `sources/bpf-next/fs/afs/rotate.c`
- Purpose: core fileserver/address rotation engine for `afs_operation`.
- Important symbols/configuration: `afs_select_fileserver()`, `afs_start_fs_iteration()`, `afs_sleep_and_retry()`, `afs_busy()`, `afs_dump_edestaddrreq()`; uses `AFS_OPERATION_*` flags and server-entry exclusion/busy/offline markers.
- Dependencies: volume status refresh, server record validation, endpoint probing, address preferences, UAE/VICE abort semantics, callback server pinning on `vnode->cb_server`.
- Integration role: decides which server/address to use, when to retry same server, when to rotate, and when to refresh VL/volume state after `VNOVOL`, `VMOVED`, `VBUSY`, capability downgrade, or transport failures.
- Risks: behavior depends on subtle interaction between raw abort code, normalized errno, replication state, file-lock constraints (`CUR_ONLY`), and in-flight probe freshness; incorrect flag handling can cause infinite retries or stale callback affinity.
- Study notes: this is the execution policy heart of the client; follow one loop through `start -> pick_server -> iterate_address -> evaluate call result`.

## `sources/bpf-next/fs/afs/rxrpc.c`
- Purpose: manages the RxRPC transport, call allocation/lifetime, synchronous and asynchronous call delivery, and callback-manager incoming calls.
- Important symbols/configuration: `afs_open_socket()`, `afs_close_socket()`, `afs_make_call()`, `afs_deliver_to_call()`, `afs_wait_for_call_to_complete()`, `afs_extract_data()`, incoming-call preallocation via `afs_charge_preallocation()`, callback ops `afs_rxrpc_callback_ops`.
- Dependencies: RxRPC kernel APIs, workqueues `afs_wq` and `afs_async_calls`, `afs_cm_incoming_call()`, YFS callback service ID, key handling, and server lookup by peer.
- Integration role: low-level transport substrate for all AFS/YFS RPCs, including outgoing request send/receive, state transitions, and incoming cache-manager RPC dispatch.
- Risks: call lifetime is intricate: refs can be owned by caller, async work item, RxRPC accept preallocation, and deferred free worker; state machine transitions must match RxRPC callbacks exactly; shutdown waits on `nr_outstanding_calls`.
- Study notes: understand `afs_call` from `internal.h` first, then read `afs_make_call()`, `afs_deliver_to_call()`, and the async wakeup path together.

## `sources/bpf-next/fs/afs/security.c`
- Purpose: key acquisition and permission caching/checking for AFS ACL-based access control.
- Important symbols/configuration: anonymous-key allocation `afs_alloc_anon_key()`, key fetchers `afs_request_key()` / `_rcu()`, permit-cache object `afs_permits`, cache insertion `afs_cache_permit()`, lookup `afs_check_permit()` / `_rcu()`, VFS hook `afs_permission()`.
- Dependencies: RxRPC keys, vnode validation/status fetch, hash table + RCU + spinlock synchronization, and vnode/volume callback break counters.
- Integration role: bridges keyrings to per-vnode access decisions and memoizes `CallerAccess` results until invalidated by callback or key change.
- Risks: cache correctness depends on callback coherency; `afs_cache_permit()` uses optimistic construction and shared hashed permit-list deduplication, so ordering/refcount rules matter; permission logic combines ACL bits with inode mode bits.
- Study notes: the cache is immutable/shareable once built; focus on invalidation rules and how anonymous access differs from keyed access.

## `sources/bpf-next/fs/afs/server.c`
- Purpose: lifecycle management for fileserver records keyed by UUID.
- Important symbols/configuration: lookup/create path `afs_lookup_server()`, address refresh `afs_check_server_record()`, GC timer/destroyer, `afs_find_server()` by `rxrpc_peer`, server active/reference accounting, and callback give-up on destruction.
- Dependencies: cell RB tree, VL address lookup, fileserver probing, peer appdata binding, workqueues/timers/RCU, and server state flags like `UNCREATED`, `CREATING`, `NEEDS_UPDATE`, `EXPIRED`.
- Integration role: maintains canonical server objects shared across volumes and operations, including their endpoint-state snapshots and procfs presence.
- Risks: creation is multi-phase and waitable; failed creation toggles `UNCREATED`/`CREATING` and records `create_error`; expiry logic depends on `active`, net/cell liveness, and flags; destroyer unbinds peer metadata and may send callback relinquish RPCs.
- Study notes: distinguish `ref` from `active`; many callers hold both semantics indirectly, which explains timer suppression and GC behavior.

## `sources/bpf-next/fs/afs/server_list.c`
- Purpose: builds and manages per-volume lists of fileservers derived from VLDB entries.
- Important symbols/configuration: `afs_alloc_server_list()`, `afs_put_serverlist()`, `afs_annotate_server_list()`, attach/reattach/detach helpers; replication mode `ro_replicating`.
- Dependencies: VLDB entry layout, server lookup/creation, cell volume-server linkage via `server->volumes`, and server-entry exclusion flags.
- Integration role: converts VLDB placement data into an ordered, reference-held server list attached to a volume and used later by rotation.
- Risks: RO release handling is policy-heavy: `NEWREPSITE` and `DONTUSE` influence exclusion and cutover; insertion-sort also deduplicates UUID matches; if all candidates disappear, the file returns `-EDESTADDRREQ`.
- Study notes: pair this with `validation.c` and `rotate.c`; replication mode affects how callback/volsync changes are interpreted.

## `sources/bpf-next/fs/afs/super.c`
- Purpose: filesystem type registration, mount option parsing, superblock setup/destruction, inode slab management, and `statfs`.
- Important symbols/configuration: `afs_fs_type`, `afs_fs_parameters`, `afs_parse_source()`, `afs_validate_fc()`, `afs_get_tree()`, `afs_fill_super()`, `afs_alloc_inode()`, `afs_kill_super()`, `afs_get_volume_status_operation`.
- Dependencies: VFS `fs_context`, cell/volume lookup, key acquisition, dynroot support, xattrs, netfs writeback hooks, vnode invalidation/mmap callback work, and mountpoint timer shutdown.
- Integration role: translates mount syntax into `afs_fs_context`, reuses or creates superblocks, activates volumes, and seeds root inode/dentry behavior.
- Risks: source parsing encodes AFS-specific syntax (`%` vs `#`, `.readonly`, `.backup`, `none`); alias detection can switch cells mid-validation; inode allocator must reset reused slab fields correctly to avoid stale state leakage.
- Study notes: read mount parsing and validation first, then inode allocation/reset logic; this file is the mount-time entry point into the rest of the subsystem.

## `sources/bpf-next/fs/afs/validation.c`
- Purpose: vnode and volume coherency validation driven by callbacks, callback expiry, and VolSync timestamps.
- Important symbols/configuration: `afs_check_validity()`, `afs_validate()`, `afs_update_volume_state()`, `afs_update_volume_creation_time()`, `afs_update_volume_update_time()`, `afs_zap_data()`.
- Dependencies: volume callback counters (`cb_v_break`, `cb_v_check`, `cb_scrub`, `cb_ro_snapshot`), vnode callback state, `afs_fetch_status()`, volume status refresh, and pagecache invalidation/unmapping.
- Integration role: enforces cache coherency before filesystem operations by deciding when callback state is no longer trustworthy and forcing status revalidation.
- Risks: correctness depends on several counters mirroring each other across volume and vnode; RO replication and restore detection use timestamp regress/advance semantics and server exclusion checks; aggressive invalidation can happen on scrub or callback uncertainty.
- Study notes: this file explains the subsystem’s coherency model best; the top comment is effectively a design note and worth treating as authoritative for the visible code.

## `sources/bpf-next/fs/afs/vl_alias.c`
- Purpose: detects whether a newly discovered cell is an alias of an existing cell.
- Important symbols/configuration: `afs_cell_detect_alias()`, `yfs_check_canonical_cell_name()`, `afs_compare_cell_roots()`, `afs_query_for_alias()`, volume/server/address comparison helpers.
- Dependencies: YFS VL capability to ask canonical cell name, temporary volume creation, cell list traversal, server-list and endpoint-state comparison.
- Integration role: reduces duplicate cell identities by linking aliases to a master `afs_cell`, which then affects mount validation and key selection.
- Risks: alias detection is heuristic when canonical YFS naming is unavailable; comparison depends on matching volume IDs and overlapping endpoint peer pointers, not just names; some paths intentionally ignore cells without certain sampled volumes.
- Study notes: this is an identity-reconciliation layer above raw DNS/VL discovery; useful when reasoning about why mount validation may switch `ctx->cell`.

## `sources/bpf-next/fs/afs/vl_list.c`
- Purpose: allocates VL server objects/lists and parses DNS resolver payloads into live VL server topology.
- Important symbols/configuration: `afs_alloc_vlserver()`, `afs_alloc_vlserver_list()`, `afs_extract_vlserver_list()`, `afs_extract_vl_addrs()`, little-endian helper `afs_extract_le16()`.
- Dependencies: DNS payload structs/constants from the resolver interface, address merge helpers, per-cell prior VL server list reuse, and RCU replacement of `vlserver->addresses`.
- Integration role: converts external DNS/NSS results into ordered `afs_vlserver_list` objects that the VL client and probe logic can consume.
- Risks: payload parsing is strict and dumps hex on malformed non-ENOMEM failures; protocol must be UDP/unspecified; address extraction must advance the buffer correctly even when later skipping a server; previous VL records are reused by name+port only.
- Study notes: good place to understand how DNS-sourced topology enters the subsystem before active probing.

## `sources/bpf-next/fs/afs/vl_probe.c`
- Purpose: probes VL servers across all known addresses to determine responsiveness, RTT, and YFS capability.
- Important symbols/configuration: `afs_send_vl_probes()`, `afs_wait_for_vl_probes()`, `afs_vlserver_probe_result()`, `afs_do_probe_vlserver()`, probe flags such as `RESPONDED`, `IS_YFS`, `LOCAL_FAILURE`.
- Dependencies: `afs_vl_get_capabilities()` RPC issuer, addr lists with priority ordering, RxRPC SRTT measurement, and per-server wait queues/spinlocks.
- Integration role: warms and refreshes VL server state so later VL cursor iteration can prefer responsive, lower-latency, and possibly YFS-capable endpoints.
- Risks: probe result aggregation mixes transport failures, aborts, and local key/memory problems; preferred address is overwritten by best RTT among responders; concurrency hinges on `AFS_VLSERVER_FL_PROBING` lock bit and `probe_outstanding`.
- Study notes: compare with fileserver probing in other files; the pattern is similar but VL probing also classifies service identity as AFS VL vs YFS VL.
