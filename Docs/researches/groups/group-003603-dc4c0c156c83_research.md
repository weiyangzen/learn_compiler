## `sources/bpf-next/fs/kernfs/file.c`
- Purpose: core file-operation layer for `kernfs` regular files, covering open/read/write/llseek/poll/mmap/notify and the lifecycle of per-open state.
- Important symbols: `struct kernfs_open_node` tracks shared state per `kernfs_node` (`event`, `poll`, `files`, `nr_mmapped`, `nr_to_release`); `kernfs_seq_*` adapts `seq_file` to active-reference rules; `kernfs_file_read_iter` and `kernfs_fop_write_iter` dispatch to `kernfs_ops`; `kernfs_notify()` bumps poll state and schedules fsnotify delivery; `kernfs_file_fops` is the VFS entrypoint; `__kernfs_create_file()` allocates and registers a file node while caching op-presence in flags.
- Dependencies/configuration: relies heavily on `kernfs-internal.h` types, `kernfs_get_active()/kernfs_put_active()`, `kernfs_locks->open_file_mutex[]`, RCU, `seq_file`, `fsnotify`, `vm_operations_struct`, and `struct kernfs_ops` callbacks from higher layers such as sysfs/cgroup-style users.
- Integration role: this is the bridge between generic VFS calls and subsystem-defined `kernfs_ops`, with extra machinery to serialize callbacks per open file, keep nodes alive during operations, and coordinate drain/release for deactivation/removal.
- Risks: callback correctness is lock-order sensitive (`of->mutex`, active refs, mmap paths); partial writes are intentionally unsupported; `seq_file` error handling around `ERR_PTR(-ENODEV)` is subtle; mmap/release accounting must stay consistent with `nr_mmapped`/`nr_to_release`; notification queueing uses a custom singly linked pending list under spinlock and RCU.
- Study notes: trace the open path (`kernfs_fop_open` -> `kernfs_get_open_node` -> optional `ops->open`) and close/drain paths together; understand why op-presence is cached in `kn->flags` for checks outside active refs; compare poll semantics with the comment block near `kernfs_generic_poll()`.

## `sources/bpf-next/fs/kernfs/inode.c`
- Purpose: inode and extended-attribute support for kernfs nodes, including persistent per-node iattr storage and VFS inode initialization/refresh.
- Important symbols: `struct kernfs_iattrs` allocation via `__kernfs_iattrs()`; `__kernfs_setattr()` and `kernfs_setattr()` persist uid/gid/timestamps/mode into `kernfs_node`; `kernfs_refresh_inode()` copies persistent attrs back into live inodes; `kernfs_get_inode()` uses `iget_locked`; `kernfs_xattr_get/set()` wrap `simple_xattr*`; `kernfs_xattr_handlers[]` exposes trusted/security/user prefixes.
- Dependencies/configuration: guarded by `root->kernfs_iattr_rwsem`; uses `ram_aops`, `kernfs_dir_iops`, `kernfs_file_fops`, `kernfs_symlink_iops`, simple xattr helpers, and `KERNFS_ROOT_SUPPORT_USER_XATTR` to gate user xattrs.
- Integration role: decouples durable kernfs metadata from transient VFS inode objects, so the same `kernfs_node` can back refreshed or re-instantiated inodes across mounts/lookups.
- Risks: `kn->mode` is mutated directly under the iattr rwsem; user xattrs are accepted only when the root flag allows it; callers must respect the no-size-change limitation in `kernfs_iop_setattr()` and `__kernfs_setattr()`.
- Study notes: pair this with `mount.c` and `file.c` to see how `inode->i_private = kn` becomes the common lookup anchor; compare `kernfs_iattrs_noalloc()` vs allocating access to understand fast-path behavior.

## `sources/bpf-next/fs/kernfs/kernfs-internal.h`
- Purpose: internal contract for kernfs implementation files, defining shared structs, helpers, and exported internal entrypoints.
- Important symbols: `struct kernfs_iattrs`, `struct kernfs_root`, `struct kernfs_super_info`; helper accessors like `kernfs_root()`, `kernfs_parent()`, `kernfs_dentry_node()`, and revision helpers for directory cache invalidation.
- Dependencies/configuration: pulls in locking, fs, xattr, fs_context, and public `linux/kernfs.h`; exposes external globals `kernfs_node_cache`, `kernfs_iattrs_cache`, and `kernfs_locks`.
- Integration role: centralizes locking assumptions (`kernfs_rwsem`, rename lock, RCU checks) and ties together inode/dir/file/symlink/mount code with shared prototypes.
- Risks: many helpers are only safe under specific lockdep/RCU conditions; `kernfs_root()` assumes parentless nodes are directories; misuse of `kernfs_parent()` outside documented protection would race rename/reparent.
- Study notes: this header is the best index for subsystem structure; read its helper comments before following call chains in the `.c` files.

## `sources/bpf-next/fs/kernfs/mount.c`
- Purpose: superblock, exportfs, and mount lifecycle implementation for kernfs instances.
- Important symbols: `kernfs_sops`; export helpers `kernfs_encode_fh()`, `kernfs_fh_to_dentry()`, `kernfs_get_parent_dentry()`; `kernfs_node_dentry()` resolves a `kernfs_node` to a dentry path; `kernfs_get_tree()` allocates `kernfs_super_info` and populates the superblock; `kernfs_kill_sb()` detaches the super from the root list.
- Dependencies/configuration: depends on `kernfs_xattr_handlers`, `kernfs_get_inode()`, root flags such as `KERNFS_ROOT_SUPPORT_EXPORTOP` and `KERNFS_ROOT_INVARIANT_PARENT`, plus UUID helpers and generic superblock utilities.
- Integration role: this is the mount-time glue between generic VFS superblock management and a particular `kernfs_root`; it also registers each live superblock in `root->supers` for later notification traversal in `file.c`.
- Risks: `kernfs_node_dentry()` assumes invariant parents for the fast ancestor walk; file-handle decoding accepts both `FILEID_KERNFS` and generic 32-bit pairs; failure paths must not leak `kernfs_super_info`.
- Study notes: connect `root->supers` here with `kernfs_notify_workfn()` in `file.c`; export support is optional and keyed off root flags rather than always enabled.

## `sources/bpf-next/fs/kernfs/symlink.c`
- Purpose: creation and path-resolution logic for kernfs symlink nodes.
- Important symbols: `kernfs_create_link()` allocates a `KERNFS_LINK` node pointing at `target_kn`; `kernfs_get_target_path()` computes a relative symlink string from parent to target; `kernfs_iop_get_link()` allocates the resolved path and registers `kfree_link` as delayed cleanup; `kernfs_symlink_iops` wires VFS methods.
- Dependencies/configuration: uses `kernfs_new_node()`, `kernfs_add_one()`, `kernfs_parent()`, `kernfs_rcu_name()`, and root `kernfs_rwsem`; ownership is copied from `target->iattr` when present.
- Integration role: symlinks are lightweight `kernfs_node`s whose actual target string is generated on demand from node topology instead of stored as a fixed path.
- Risks: relative-path generation walks both parent and target ancestry and must honor `PATH_MAX`; correctness depends on holding `kernfs_rwsem` while traversing names and parents.
- Study notes: useful example of kernfs storing relationships as node references rather than materialized strings.

## `sources/bpf-next/fs/libfs.c`
- Purpose: generic VFS helper library for simple/pseudo/in-memory filesystems, providing common inode, directory, buffer, transaction, offset-map, fsync, and dentry utilities.
- Important symbols: `simple_getattr/statfs/lookup/open/link/unlink/rmdir/rename/setattr`; dcache-backed directory ops (`dcache_dir_*`, `simple_dir_operations`); offset-based directory iteration (`simple_offset_*`, `simple_offset_dir_operations`); pagecache helpers (`ram_aops`, `simple_write_begin/end`); pseudo-fs scaffolding (`init_pseudo()`); transaction helpers (`simple_transaction_*`); simple attribute helpers (`simple_attr_*`); export helpers (`generic_encode_ino32_fh`, `generic_fh_to_*`); stashed-dentry helpers; empty-dir helpers; casefold helpers under `CONFIG_UNICODE`.
- Dependencies/configuration: wide VFS dependency surface; optional behavior compiled under `CONFIG_UNICODE` and `CONFIG_FS_ENCRYPTION`; many functions are exported for reuse across unrelated filesystems.
- Integration role: kernfs directly consumes several helpers from here, notably `simple_statfs`, `ram_aops`, `noop_fsync`, `kfree_link`, and empty-dir support; lockd `procfs.c` uses `simple_transaction_*` and `simple_read_from_buffer`.
- Risks: several helpers intentionally omit full filesystem semantics (`simple_setattr` ignores on-disk size handling, `noop_fsync` is a stub, direct-write fallback has nuanced error accounting); offset-map helpers require caller serialization; recursive removal mutates dentries/inodes aggressively.
- Study notes: treat this as infrastructure, not one subsystem; for kernfs/lockd research, focus on helpers actually referenced by the provided files.

## `sources/bpf-next/fs/lockd/Makefile`
- Purpose: build description for the lockd subsystem and its generated XDR artifacts.
- Important symbols/configuration: `obj-$(CONFIG_LOCKD) += lockd.o`; optional objects behind `CONFIG_LOCKD_V4` and `CONFIG_PROC_FS`; `ccflags-y += -I$(src)` for trace includes; `xdrgen` phony target generates `../../include/linux/sunrpc/xdrgen/nlm4.h`, `nlm4xdr_gen.h`, and `nlm4xdr_gen.c` from `Documentation/sunrpc/xdr/nlm4.x`.
- Dependencies/integration: normal builds use checked-in generated files; regeneration depends on the Python-based `tools/net/sunrpc/xdrgen/xdrgen`.
- Risks: manual edits to generated XDR files will be overwritten; ABI-sensitive protocol updates require regenerating both declarations and source from the `.x` spec.
- Study notes: this file explains why both handwritten (`clnt4xdr.c`) and generated (`nlm4xdr_gen.c`) XDR code coexist.

## `sources/bpf-next/fs/lockd/clnt4xdr.c`
- Purpose: client-side XDR encoder/decoder for NLM version 4 RPC messages.
- Important symbols: size macros such as `NLM4_lockargs_sz`; offset helpers `loff_t_to_s64()` and `nlm4_compute_offsets()`; primitive encoders/decoders for booleans, cookies, netobjs, status, holders, and locks; `nlm4_xdr_enc_*` / `nlm4_xdr_dec_*`; `nlm4_procedures[]`; exported `nlm_version4`.
- Dependencies/configuration: compiled when `CONFIG_LOCKD_V4` is enabled; uses `struct nlm_args`, `struct nlm_res`, `lockd_set_file_lock_range4()`, SunRPC XDR stream APIs, and NFSv3 file-handle sizing.
- Integration role: supplies the client RPC procedure table used by `host.c`/`clntproc.c` when talking to NLMv4 peers.
- Risks: protocol encoding is byte-precise and bounded by compile-time size checks; status values are intentionally handled in network byte order; lock-range conversion clamps to NLMv4 protocol limits and uses zero length for EOF.
- Study notes: compare with `clntxdr.c` to see the exact v3/v4 wire differences, especially 32-bit vs 64-bit offsets and expanded status enum.

## `sources/bpf-next/fs/lockd/clntlock.c`
- Purpose: client-side handling for blocking locks, GRANTED callbacks, and lock reclaim after server reboot.
- Important symbols: global `nlm_blocked` list with `nlm_blocked_lock`; `nlmclnt_init()/done()` bootstrap and teardown lockd/NLM host state; `nlmclnt_prepare_block/queue_block/dequeue_block/wait`; `nlmclnt_grant()` matches callback notifications to blocked requests; `nlmclnt_recovery()` and `reclaimer()` replay granted locks after reboot.
- Dependencies/configuration: depends on `lockd_up/down`, `nlmclnt_lookup_host`, `nlm_bind_host`, `nsm_monitor`-driven recovery state, and kthread infrastructure.
- Integration role: this file provides the long-lived client-side state machine around asynchronous server behavior that `clntproc.c` alone cannot express.
- Risks: blocked-lock matching deliberately ignores cookies and matches on range, pseudopid, peer address, and file handle; reclaim thread restart logic depends on `h_nsmstate`; comment notes “borken server” polling behavior and callback loss.
- Study notes: read together with `clntproc.c` to understand the split between RPC issuance and higher-level waiting/recovery.

## `sources/bpf-next/fs/lockd/clntproc.c`
- Purpose: main client-side NLM RPC procedure driver for TEST/LOCK/UNLOCK/CANCEL/RECLAIM flows.
- Important symbols: `nlmclnt_proc()` dispatches fcntl-style commands; `nlm_alloc_call()` / `nlmclnt_release_call()` manage `struct nlm_rqst`; `nlmclnt_setlockargs()` fills wire arguments; `nlmclnt_call()` is the synchronous RPC/retry/grace loop; `nlm_async_call()` and `nlm_async_reply()` wrap async SunRPC tasks; `nlmclnt_lock()`, `nlmclnt_unlock()`, `nlmclnt_cancel()`, and `nlmclnt_reclaim()` implement operation-specific behavior; `nlm_stat_to_errno()` maps wire status to kernel errno.
- Dependencies/configuration: uses SunRPC, NFS file credentials/handles, `struct nlm_host`, `nsm_local_state`, `nlmclnt_wait()` from `clntlock.c`, and callback hooks from `struct nlmclnt_operations`.
- Integration role: central client control plane translating Linux file-lock requests into NLM RPCs and synchronizing remote decisions with local VFS lock state.
- Risks: lock flow is subtle because local VFS lock state is manipulated before and after remote RPCs; blocking lock cancellation uses async retries; server grace-period handling is intertwined with reboot recovery; pseudopid lockowner allocation must stay stable across operations.
- Study notes: the comments around `nlmclnt_lock()` explain a historical interoperability workaround; follow the `fl->fl_ops` private lockowner lifecycle carefully.

## `sources/bpf-next/fs/lockd/clntxdr.c`
- Purpose: client-side XDR encoder/decoder for NLM versions 1 and 3, plus registration of supported client-side program versions.
- Important symbols: `NLM_*_sz` size macros; 32-bit offset helpers `loff_t_to_s32()` / `nlm_compute_offsets()`; primitive encoders/decoders mirroring `clnt4xdr.c`; `nlm_xdr_enc_*` / `nlm_xdr_dec_*`; procedure table `nlm_procedures[]`; `nlm_program` with versions 1, 3, and optionally 4.
- Dependencies/configuration: always provides v1/v3, conditionally references `nlm_version4` under `CONFIG_LOCKD_V4`; uses NFSv2 file-handle size for older protocols.
- Integration role: defines the SunRPC `rpc_program` used by `host.c` when constructing peer RPC clients; this is the root protocol table for lockd client traffic.
- Risks: older protocols truncate or clamp offsets to 32-bit semantics; decode paths must accept some nonstandard server behavior such as empty HPUX cookies.
- Study notes: this file is the protocol-version switchboard; compare its `nlm_program` with `nlm.h` proc numbers and `clnt4xdr.c`’s version object.

## `sources/bpf-next/fs/lockd/host.c`
- Purpose: shared client/server host-cache management for NLM peers, including RPC client binding, GC, and reboot tracking.
- Important symbols: `struct nlm_lookup_host_info`; hash helpers for IPv4/IPv6 addresses; `nlm_alloc_host()` / `nlm_destroy_host_locked()`; `nlmclnt_lookup_host()` and `nlmsvc_lookup_host()`; `nlmclnt_release_host()` / `nlmsvc_release_host()`; `nlm_bind_host()` and `nlm_rebind_host()`; `nlm_host_rebooted()`; shutdown and GC helpers.
- Dependencies/configuration: depends on netns state in `struct lockd_net`, NSM handle cache from `mon.c`, SunRPC client creation flags, and NLM version tables from `clntxdr.c`.
- Integration role: this is the shared identity/cache layer for remote peers, ensuring lock state, NSM tracking, and RPC transport reuse are all keyed consistently by address/protocol/version/netns.
- Risks: lifetimes are split across refcounts plus mark-and-sweep GC; server and client host tables have different release semantics; UDP peers need periodic `rpc_force_rebind`; shutdown must synchronize with ongoing async RPC users.
- Study notes: understand the distinction between `h_state` and `h_nsmstate`; `nlmclnt_shutdown_rpc_clnt()` exists specifically to cancel outstanding client tasks without racing host destruction.

## `sources/bpf-next/fs/lockd/lockd.h`
- Purpose: main internal header for lockd, defining shared structs, constants, protocol metadata, and cross-file prototypes.
- Important symbols: debug flags; wire-status aliases like `nlm4_deadlock`; `struct nlm_host`, `struct nsm_handle`, `struct nlm_lockowner`, `struct nlm_wait`, `struct nlm_rqst`, `struct nlm_file`, `struct nlm_block`; helper accessors `nlm_addr()`, `nlm_srcaddr()`; request validation `nlm_privileged_requester()`; lock comparison and `lockd_set_file_lock_range4()`.
- Dependencies/configuration: references `CONFIG_LOCKD_V4`, IPv6 helpers, SunRPC, exportfs, and lockd netns state; exposes interfaces implemented across `host.c`, `clntproc.c`, `clntlock.c`, `mon.c`, and server-side files not included here.
- Integration role: this header is the subsystem’s shared ABI within the kernel source tree; all provided lockd `.c` files depend on its type layout and prototypes.
- Risks: structure fields are concurrency-heavy and many are manipulated under different locks depending on client/server role; several prototypes refer to files not present here, so only local call contracts are visible.
- Study notes: use this as the map before reading the implementation files; `struct nlm_host` is especially central.

## `sources/bpf-next/fs/lockd/mon.c`
- Purpose: kernel-side NSM (rpc.statd) client used by lockd to monitor peer reboot state.
- Important symbols: local protocol constants `NSM_PROGRAM`, `NSM_VERSION`, proc enum; `struct nsm_args` and `struct nsm_res`; `nsm_create()`; `nsm_mon_unmon()` shared MON/UNMON RPC helper; public `nsm_monitor()`, `nsm_unmonitor()`, `nsm_get_handle()`, `nsm_reboot_lookup()`, `nsm_release()`; handle-cache helpers and XDR encode/decode routines; `nsm_program`.
- Dependencies/configuration: talks to loopback `rpc.statd` over SunRPC TCP; uses per-net `lockd_net.nsm_handles`; shares `struct nsm_handle` and reboot notification state with `host.c`.
- Integration role: provides the persistent monitoring link between lockd and local statd so remote peer reboots can trigger host recovery/resource release.
- Risks: correctness depends on unique `sm_priv` cookies generated by `nsm_init_private()`; hostname-vs-address cache keying changes with global `nsm_use_hostnames`; monitor/unmonitor failures degrade recovery behavior.
- Study notes: follow the cookie flow from `nsm_init_private()` to `nsm_reboot_lookup()`; this file explains where `h_nsmstate` updates originate.

## `sources/bpf-next/fs/lockd/netlink.c`
- Purpose: auto-generated Generic Netlink family registration for lockd control operations.
- Important symbols: attribute policy `lockd_server_set_nl_policy`; ops table `lockd_nl_ops[]` with `LOCKD_CMD_SERVER_SET` and `LOCKD_CMD_SERVER_GET`; exported `struct genl_family lockd_nl_family`.
- Dependencies/configuration: generated from `Documentation/netlink/specs/lockd.yaml`; handlers are declared in `netlink.h` and implemented elsewhere; `parallel_ops = true`, `netnsok = true`.
- Integration role: exposes a structured userspace control plane for per-netns lockd server settings such as grace time and TCP/UDP ports.
- Risks: file is generated, so edits belong in the YAML spec or generator flow; kernel/user ABI is tied to `uapi/linux/lockd_netlink.h`.
- Study notes: read with `netlink.h` and `netns.h`; this file contains only registration/policy, not business logic.

## `sources/bpf-next/fs/lockd/netlink.h`
- Purpose: generated internal header for lockd’s Generic Netlink integration.
- Important symbols: declarations for `lockd_nl_server_set_doit()`, `lockd_nl_server_get_doit()`, and `lockd_nl_family`.
- Dependencies/configuration: generated from the same netlink YAML spec as `netlink.c`; includes both generic netlink headers and the UAPI lockd netlink header.
- Integration role: thin declaration bridge between generated family boilerplate and hand-written handler implementations elsewhere.
- Risks: same regeneration caveat as `netlink.c`; symbol signatures are part of the internal contract used by family registration.
- Study notes: little logic here; useful mainly for locating entrypoints.

## `sources/bpf-next/fs/lockd/netns.h`
- Purpose: defines per-network-namespace state for lockd.
- Important symbols: `struct lockd_net` with `nlmsvc_users`, `next_gc`, `nrhosts`, configurable `gracetime`, `tcp_port`, `udp_port`, delayed work `grace_period_end`, `lockd_manager`, and `nsm_handles`; `extern unsigned int lockd_net_id`.
- Dependencies/configuration: depends on lock-manager infrastructure and `netns/generic.h`; used by host GC, procfs operations, and likely netlink/server setup code outside this subset.
- Integration role: central state bucket keyed by network namespace, letting lockd hosts, NSM handles, and server configuration stay isolated per netns.
- Risks: fields are touched from multiple subsystems with different synchronization strategies not fully visible here.
- Study notes: this struct explains repeated `net_generic(net, lockd_net_id)` lookups across the provided lockd files.

## `sources/bpf-next/fs/lockd/nlm.h`
- Purpose: protocol constant definitions for the Network Lock Manager wire protocol.
- Important symbols: offset maxima `NLM_OFFSET_MAX`, `NLM4_OFFSET_MAX`; status enum values `NLM_LCK_*` and v4-only extensions; RPC program number `NLM_PROGRAM`; procedure numbers `NLMPROC_*` including async message/result ops and share/free-all ops.
- Dependencies/configuration: `CONFIG_LOCKD_V4` governs extended status values; consumed by XDR tables, RPC dispatch, and status mapping code.
- Integration role: canonical protocol-number header shared across client, server, and generated XDR code.
- Risks: these constants are protocol ABI; mismatches with generated XDR specs or RPC tables would be severe.
- Study notes: use this header to decode the procedure arrays in `clntxdr.c` and `clnt4xdr.c`.

## `sources/bpf-next/fs/lockd/nlm4xdr_gen.c`
- Purpose: generated server-side XDR encode/decode implementation for NLMv4 service procedures.
- Important symbols: many `xdrgen_decode_*` / `xdrgen_encode_*` helpers for protocol types; exported service wrappers like `nlm4_svc_decode_nlm4_lockargs()` and `nlm4_svc_encode_nlm4_res()`.
- Dependencies/configuration: generated from `Documentation/sunrpc/xdr/nlm4.x`; depends on `nlm4xdr_gen.h`, `linux/sunrpc/xdrgen/*`, and service-side SunRPC types (`svc_rqst`).
- Integration role: unlike the handwritten client XDR files, this supplies server-side marshaling glue for svc handlers, including share and notify message types not shown in the handwritten client path.
- Risks: generated code is ABI-sensitive and should not be hand-edited; union switching on network-byte-order enum values is easy to misread; string length enforcement comes from generated guards.
- Study notes: compare with `clnt4xdr.c`: same protocol family, but this file targets svc-side request/response objects and covers a broader set of message types.

## `sources/bpf-next/fs/lockd/nlm4xdr_gen.h`
- Purpose: generated declarations for the NLMv4 server-side XDR helpers.
- Important symbols: prototypes for `nlm4_svc_decode_*` and `nlm4_svc_encode_*`; includes generated type definitions from `linux/sunrpc/xdrgen/nlm4.h`.
- Dependencies/configuration: regenerated from the XDR spec alongside `nlm4xdr_gen.c`.
- Integration role: internal interface for NLMv4 service dispatch code to call generated encoders/decoders.
- Risks: same regeneration/ABI caveat as the generated `.c`.
- Study notes: minimal logic; mainly useful to see which argument/result shapes are supported by the generated server marshaller.

## `sources/bpf-next/fs/lockd/procfs.c`
- Purpose: procfs control surface for ending the lockd grace period.
- Important symbols: `nlm_end_grace_write()` accepts only inputs starting with `Y`, `y`, or `1` and calls `locks_end_grace(&ln->lockd_manager)`; `nlm_end_grace_read()` reports whether grace is over; `lockd_end_grace_proc_ops`; `lockd_create_procfs()` and `lockd_remove_procfs()`.
- Dependencies/configuration: built when `CONFIG_PROC_FS` is enabled; uses `simple_transaction_get()`, `simple_read_from_buffer()`, current task netns, and `struct lockd_net`.
- Integration role: lightweight administrative compatibility interface for querying and forcing grace-period completion from userspace.
- Risks: write parser is intentionally tiny; proc entries are global names but behavior is per-current-netns due to `current->nsproxy->net_ns`.
- Study notes: pair with `procfs.h`; this is a simple example of lockd using libfs helper APIs.

## `sources/bpf-next/fs/lockd/procfs.h`
- Purpose: conditional declaration wrapper for lockd procfs support.
- Important symbols: real prototypes when `CONFIG_PROC_FS` is enabled; no-op inline fallbacks otherwise.
- Dependencies/configuration: compile-time gated by `IS_ENABLED(CONFIG_PROC_FS)`.
- Integration role: lets common initialization code call procfs setup/teardown unconditionally.
- Risks: none beyond the usual config-dependent feature presence.
- Study notes: standard kernel pattern for optional subsystems.

## `sources/bpf-next/fs/lockd/share.h`
- Purpose: declarations for DOS share management in lockd.
- Important symbols: `LOCKD_SHARE_SVID` synthetic lockowner id; `struct nlm_share` with owner handle, access mode, deny mode, and links to host/file; prototypes for `nlmsvc_share_file()`, `nlmsvc_unshare_file()`, and `nlmsvc_traverse_shares()`.
- Dependencies/configuration: depends on `struct nlm_host`, `struct nlm_file`, and `xdr_netobj`; implemented elsewhere.
- Integration role: extends lockd beyond byte-range locks to NLM share semantics, while reusing the same host/file infrastructure.
- Risks: only declarations are visible here, so behavior and locking rules are not present in this subset.
- Study notes: useful mostly as a type/prototype reference when reading server-side lockd code outside this work item.
