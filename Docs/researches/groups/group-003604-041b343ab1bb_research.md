## `sources/bpf-next/fs/lockd/svc.c`
- Purpose: top-level lockd service lifecycle for the kernel NLM server. It owns module/sysctl parameters, per-net namespace startup/shutdown, RPC service registration, listener creation, grace-period management, request dispatch, and generic netlink get/set hooks.
- Important symbols/config: `lockd_up()` / `lockd_down()` are the public reference-counted entrypoints; `nlmsvc_serv`, `nlmsvc_users`, and `nlmsvc_mutex` serialize global service lifetime; per-net lifetime is tracked via `struct lockd_net::nlmsvc_users`. Tunables are `nlm_grace_period`, `nlm_timeout`, `nlm_udpport`, `nlm_tcpport`, plus sysctls under `fs/nfs/*`. `nlmsvc_program` binds NLM versions 1/3/4 and authentication via `lockd_authenticate()`.
- Dependencies/integration: depends heavily on SUNRPC server APIs (`svc_create`, `svc_recv`, `svc_xprt_create`, `svc_set_num_threads`), VFS grace helpers (`locks_start_grace`, `locks_end_grace`), per-net registration, procfs and generic netlink helpers from sibling lockd files, and host cleanup helpers such as `nlm_shutdown_hosts*()`. `nlmsvc_dispatch()` is the shared decode/execute/encode path consumed by version tables in `svcproc.c` / `svc4proc.c`.
- Risks: global and per-net refcounting interact, so ordering bugs can strand listeners or grace work; `lockd_down_net()` BUGs on underflow; address notifiers touch global `nlmsvc_serv`; listener creation requires both UDP and TCP, and cleanup aggressively destroys transports on failure.
- Study notes: compare `get_lockd_grace_period()` with `set_grace_period()` to understand restart semantics; netlink `lockd_nl_server_set_doit()` updates both per-net state and init-net legacy globals; callbacks are allowed to bypass `svc_set_client()` via `is_callback()`.

## `sources/bpf-next/fs/lockd/svc4proc.c`
- Purpose: NLMv4 RPC procedure implementations and the v4 procedure table. It translates xdrgen-generated v4 wire structs into legacy lockd internal types, runs core lock/share operations, and emits synchronous or async callback-style replies.
- Important symbols/config: wrapper structs such as `nlm4_lockargs_wrapper` embed xdrgen types first and carry legacy `nlm_lock`/`nlm_cookie` side data; `static_assert(offsetof(..., xdrgen) == 0)` protects ABI assumptions for the dispatch layer. `nlm4svc_procedures[]` maps each `NLMPROC4_*` to decode/encode functions and storage sizes; `nlmsvc_version4` exports the service version descriptor.
- Dependencies/integration: depends on `nlm4xdr_gen.h` decode/encode helpers, generic core helpers from `svclock.c`/`svcshare.c` (`nlmsvc_lock`, `nlmsvc_unlock`, `nlmsvc_share_file`, `nlmsvc_cancel_blocked`), host lookup/monitoring hooks, and `nlmsvc_dispatch()` from `svc.c`. Async procedures route through `nlm4svc_callback()` and `nlm_async_reply()`.
- Risks: many conversions are manual and duplicated (`nlm4svc_lookup_file`, `nlm4_lock_to_nlm_lock`, `nlm4_netobj_to_cookie`), so length/range validation is easy to miss; callback ownership is subtle because `nlm4svc_callback()` consumes the host reference; grace-period handling differs across lock/share/unshare paths and is easy to regress.
- Study notes: `nlm4svc_lookup_file()` is the key bridge from wire lock to `struct file_lock`; it enforces `OFFSET_MAX` bounds and sets `fl_lmops = &nlmsvc_lock_operations`. The `_MSG` procedures are not “fire and forget”; they compute a response into `struct nlm_res` and send it asynchronously via the paired `*_RES` callback.

## `sources/bpf-next/fs/lockd/svclock.c`
- Purpose: server-side blocked-lock state machine. It tracks pending NLM locks, integrates VFS deferred locking callbacks, retries timed work, sends GRANTED callbacks, and manages lockowner objects shared with VFS.
- Important symbols/config: global blocked queue is `nlm_blocked` protected by `nlm_blocked_lock`; `struct nlm_block` lifetime is kref-based via `nlmsvc_release_block()`. Core APIs are `nlmsvc_lock()`, `nlmsvc_testlock()`, `nlmsvc_unlock()`, `nlmsvc_cancel_blocked()`, `nlmsvc_retry_blocked()`, and `nlmsvc_grant_reply()`. `nlmsvc_lock_operations` exposes `lm_notify`, `lm_grant`, and owner ref hooks to `fs/locks.c`.
- Dependencies/integration: depends on VFS file locking (`vfs_lock_file`, `vfs_test_lock`, `vfs_cancel_lock`, `locks_delete_block`), lockd RPC helpers (`nlm_alloc_call`, `nlm_async_call`), and file/host management from sibling lockd files. The retry timer in `svc.c` wakes lockd so `nlmsvc_retry_blocked()` can process this list.
- Risks: comments explicitly acknowledge weak synchronization around the global blocked list; RPC callbacks can requeue blocks while others traverse them. `nlmsvc_grant_release()` notes a known rule violation because release may grab a mutex from RPC callback context. Cookie matching drives `GRANTED_RES` correlation, so uniqueness and lifetime matter.
- Study notes: `nlmsvc_lock()` has three important modes: immediate grant, async/deferred local filesystem handling, and protocol-level “blocked” tracking for lockd callbacks. `nlmsvc_find_lockowner()` plus `nlmsvc_locks_init_private()` explain how remote `svid`/host pairs become VFS lock owners.

## `sources/bpf-next/fs/lockd/svcproc.c`
- Purpose: legacy NLM v1/v3 RPC procedure implementations and procedure tables. It decodes classic `struct nlm_args`, acquires host/file state, dispatches core lock/share operations, and adapts internal status codes to wire-visible statuses.
- Important symbols/config: `cast_status()` is the key compatibility shim; with `CONFIG_LOCKD_V4` it preserves extra statuses, otherwise it collapses internal values like `nlm__int__stale_fh` into older errors. `nlmsvc_retrieve_args()` centralizes host lookup, NSM monitoring, file lookup, and `file_lock` setup. `nlmsvc_procedures[]`, `nlmsvc_version1`, and `nlmsvc_version3` define the RPC ABI surface.
- Dependencies/integration: uses decode/encode helpers from `xdr.c`, core operations from `svclock.c` / `svcshare.c`, and callback RPC helpers (`nlm_async_reply`). Shared dispatch is `nlmsvc_dispatch()` from `svc.c`.
- Risks: v1/v3 wire compatibility forces status squashing, which can hide richer failure causes; `_MSG` handlers first look up the host again and then invoke a second function to fill the reply, so host/file ownership and error paths are subtle; `FREE_ALL` intentionally skips file lookup, so `nlmsvc_retrieve_args(..., NULL)` behavior matters.
- Study notes: compared with `svc4proc.c`, this file shows the pre-xdrgen path: single `struct nlm_args`, manual XDR sizing constants (`Ck`, `St`, `No`, `Rg`), and fewer explicit range checks in the procedure layer.

## `sources/bpf-next/fs/lockd/svcshare.c`
- Purpose: DOS-style share reservation tracking for lockd. It is separate from POSIX byte-range locks and maintains a per-file linked list of `struct nlm_share`.
- Important symbols/config: `nlmsvc_share_file()` inserts or updates a share after conflict checks on `(requested access & existing mode)` and `(requested mode & existing access)`; `nlmsvc_unshare_file()` removes the matching host/owner entry; `nlmsvc_traverse_shares()` bulk-cleans shares for matching hosts.
- Dependencies/integration: operates on `struct nlm_file` from `svcsubs.c` and is invoked from `svcproc.c` and `svc4proc.c` for `SHARE`/`UNSHARE` procedures. Uses `nlmsvc_file_cannot_lock()` from lockd core and raw `kmalloc` storage with owner bytes packed after the struct.
- Risks: no explicit locking is visible here around `file->f_shares`, so callers must ensure appropriate serialization; owner comparison is bytewise and assumes stable owner-handle contents; unshare returns success even when absent by spec, which can mask state drift.
- Study notes: this is not VFS `file_lock` based. It is a lightweight lockd-only reservation layer used for DOS share semantics, so it is worth studying separately from `svclock.c`.

## `sources/bpf-next/fs/lockd/svcsubs.c`
- Purpose: support layer for lockd server file/lock/share resource management. It owns the global NLM file hash, opens/closes backing files through `nlmsvc_ops`, and traverses files to reclaim resources by host, superblock, or IP.
- Important symbols/config: `nlm_lookup_file()` hashes `struct nfs_fh` into `nlm_files[]`, opens read/write backing files lazily via `nlm_do_fopen()`, and refcounts `struct nlm_file::f_count`; `nlm_release_file()` reclaims unused file records. Resource cleanup flows through `nlm_traverse_files()`, `nlmsvc_free_host_resources()`, `nlmsvc_invalidate_all()`, `nlmsvc_unlock_all_by_sb()`, and `nlmsvc_unlock_all_by_ip()`.
- Dependencies/integration: depends on exported lockd binding ops (`nlmsvc_ops->fopen/fclose`), VFS lock lists via `locks_inode_context()` and `for_each_file_lock`, plus share/block cleanup helpers from `svcshare.c` and `svclock.c`. This is the bridge between NFS file handles and actual kernel `struct file` objects used by locking code.
- Risks: global `nlm_file_mutex` is central and can serialize many paths; `nlm_traverse_locks()` must drop/reacquire spinlocks and restart after unlocking, which is correct but fragile; file lifetime is not pure refcounting because VFS lock splitting is invisible, so cleanup relies on full scans and invariants.
- Study notes: `nlm_file_inuse()` is the core leak-prevention check; it considers NLM refs, blocked locks, shares, and any VFS lock whose `fl_lmops` is `&nlmsvc_lock_operations`. The helper match functions show the main reclamation strategies: same host, all clients, same superblock, same server IP.

## `sources/bpf-next/fs/lockd/svcxdr.h`
- Purpose: inline helpers for decoding/encoding common NLM XDR primitives shared by server-side XDR code.
- Important symbols/config: `svcxdr_decode_stats`, `svcxdr_encode_stats`, `svcxdr_decode_string`, `svcxdr_decode_cookie`, `svcxdr_encode_cookie`, `svcxdr_decode_owner`, and `svcxdr_encode_owner`. The implementation hard-limits cookies to `NLM_MAXCOOKIELEN` and special-cases zero-length cookies by synthesizing a four-byte zero cookie.
- Dependencies/integration: built on `struct xdr_stream` helpers from SUNRPC and the NLM type definitions in `xdr.h`. Consumed by `xdr.c` and likely v4 XDR code generation wrappers.
- Risks: the comment notes protocol cookies may be up to 1024 bytes, but this implementation only accepts 32; owner objects allow up to `XDR_MAX_NETOBJ`, so downstream consumers must still size-check before copying.
- Study notes: `svcxdr_decode_string()` does not NUL-terminate; callers must use returned length. The HPUX empty-cookie quirk is explicitly encoded here, so it is protocol compatibility behavior, not accidental fallback.

## `sources/bpf-next/fs/lockd/trace.c`
- Purpose: translation unit that instantiates lockd tracepoints.
- Important symbols/config: `#define CREATE_TRACE_POINTS` before including `trace.h` causes the trace event definitions to emit storage.
- Dependencies/integration: tied directly to `trace.h`; build systems must compile exactly one such TU for the tracepoint provider.
- Risks: minimal, but duplicate `CREATE_TRACE_POINTS` in another TU would break the build or violate ODR-like expectations.
- Study notes: all interesting tracing semantics live in `trace.h`; this file only materializes them.

## `sources/bpf-next/fs/lockd/trace.h`
- Purpose: tracepoint definitions for lockd client-visible lock operations.
- Important symbols/config: `TRACE_SYSTEM lockd`; `NLM_STATUS_LIST` conditionally includes extra v4 statuses under `CONFIG_LOCKD_V4`; `DECLARE_EVENT_CLASS(nlmclnt_lock_event)` captures owner-handle CRC, `svid`, file-handle hash, range, socket address, and NLM status; concrete events are `nlmclnt_test`, `nlmclnt_lock`, `nlmclnt_unlock`, and `nlmclnt_grant`.
- Dependencies/integration: uses tracing infrastructure, `crc32_le` to anonymize owner handles, and `nfs_fhandle_hash()` for compact file-handle display. Included by code that emits tracepoints and by `trace.c` for definition.
- Risks: event payload intentionally hashes rather than dumps raw owner/file handle content, so debugging exact wire state may still require other instrumentation; status enumeration depends on the protocol config and must stay in sync with NLM constants.
- Study notes: `show_nlm_status()` maps on-wire `__be32` status after `be32_to_cpu` in `TP_fast_assign`, so trace output is human-readable without manual decoding.

## `sources/bpf-next/fs/lockd/xdr.c`
- Purpose: manual XDR decode/encode implementation for classic NLM arguments and replies used by both lockd server and client paths.
- Important symbols/config: `svcxdr_decode_fhandle()` constrains file handles to exactly `NFS2_FHSIZE`; `svcxdr_decode_lock()` parses caller/fh/owner/svid/range into `struct nlm_lock`; public decoders include `nlmsvc_decode_*`, and encoders include `nlmsvc_encode_testres`, `nlmsvc_encode_res`, `nlmsvc_encode_shareres`. Range conversion helpers `s32_to_loff_t()` / `loff_t_to_s32()` clamp to `NLM_OFFSET_MAX`.
- Dependencies/integration: uses helper primitives from `svcxdr.h` and type declarations in `xdr.h`. Consumed by `svcproc.c` procedure tables.
- Risks: several protocol constraints are narrower than spec, notably file-handle length and cookie length; `nlmsvc_decode_shareargs()` even comments that original range checks are missing; legacy 32-bit range encoding means large offsets are saturated on encode.
- Study notes: lock decoding initializes `file_lock` as read lock by default and later callers flip to write/unlock based on higher-level booleans. `nlmsvc_encode_testrply()` conditionally appends holder info only for `nlm_lck_denied`.

## `sources/bpf-next/fs/lockd/xdr.h`
- Purpose: shared NLM wire-type declarations and classic decoder/encoder prototypes.
- Important symbols/config: defines wire-limit constants `SM_MAXSTRLEN`, `SM_PRIV_SIZE`, `NLM_MAXCOOKIELEN`, `NLM_MAXSTRLEN`; wire-status macros such as `nlm_granted`, `nlm_lck_denied`, `nlm_lck_blocked`; primary protocol structs are `nlm_lock`, `nlm_cookie`, `nlm_args`, `nlm_res`, and `nlm_reboot`.
- Dependencies/integration: included by XDR code and service procedure implementations; `struct nlm_lock` embeds a full `struct file_lock`, so protocol objects are directly coupled to VFS lock machinery.
- Risks: `struct nlm_lock` mixes wire fields (`caller`, `oh`, `svid`) with derived fields (`lock_start`, `lock_len`, `fl`), so callers must know which members are authoritative at each stage.
- Study notes: this header explains why many service paths can pass protocol objects directly into VFS lock helpers after a small amount of setup.

## `sources/bpf-next/fs/locks.c`
- Purpose: core VFS locking subsystem for BSD flock, POSIX record locks, OFD locks, and leases. This is the substrate that lockd plugs into through `lock_manager_operations`.
- Important symbols/config: lock context allocation is via `locks_get_lock_context()`; public primitives include `vfs_lock_file()`, `vfs_test_lock()`, `vfs_cancel_lock()`, `locks_delete_block()`, `locks_remove_posix()`, `locks_remove_file()`, and lease helpers such as `vfs_setlease()` / `__break_lease()`. Global state includes per-CPU `file_lock_list`, `blocked_hash` for deadlock detection, and slab caches for contexts/locks/leases.
- Dependencies/integration: lockd relies on deferred-lock support here: `FILE_LOCK_DEFERRED`, `lm_notify`, `lm_grant`, `lm_get_owner`, `lm_put_owner`, and `locks_delete_block()` are the key interfaces used by `svclock.c`. Tracepoints are emitted via `trace/events/filelock.h`, and `/proc/locks` walks the global structures under `CONFIG_PROC_FS`.
- Risks: concurrency is intricate. POSIX lock insertion, blocker trees, and deadlock detection require consistent use of `flc_lock`, `blocked_lock_lock`, and `file_rwsem`; lock managers must obey the async `->lock()` contract precisely. Lease breaking mixes signals, callbacks, and wait queues, so incorrect `lm_*` implementations can wedge callers.
- Study notes: for lockd work, focus on `__locks_insert_block`, `__locks_delete_block`, `locks_wake_up_blocks`, `posix_lock_inode`, and the `vfs_lock_file()` contract comment. Those explain how remote lock managers are expected to integrate with the VFS.

## `sources/bpf-next/fs/mbcache.c`
- Purpose: generic metadata block cache used for deduplicated key/value entries, primarily by ext2/ext4 extended-attribute code.
- Important symbols/config: `struct mb_cache` owns a fixed-size hash table (`c_hash`), LRU-like list (`c_list`), entry count, shrinker, and background shrink work. Main APIs are `mb_cache_create()`, `mb_cache_destroy()`, `mb_cache_entry_create()`, `mb_cache_entry_find_first/next()`, `mb_cache_entry_get()`, `mb_cache_entry_delete_or_get()`, `mb_cache_entry_touch()`, and `mb_cache_entry_wait_unused()`.
- Dependencies/integration: uses `hlist_bl` bucket locks for hash lookup, a global `mb_entry_cache` slab, VM shrinkers, and workqueues for pressure control. Entries are reusable by key and uniquely identified by key/value pair, which is central to ext* xattr dedup workflows.
- Risks: `c_entry_count` is checked locklessly for shrink scheduling, so it is only heuristic; deletion semantics depend on entry refcount transitions (`2` means hash ref plus caller ref during setup, `1` means only hash/LRU ownership); callers must respect reusable-vs-unique semantics or they can observe confusing duplicates.
- Study notes: `mb_cache_entry_delete_or_get()` is the key race-resolution primitive: delete only if unused, otherwise return a referenced live entry. Shrinker behavior is second-chance style through `MBE_REFERENCED_B`.

## `sources/bpf-next/fs/minix/Kconfig`
- Purpose: Kconfig definitions for Minix filesystem support and endianness-related build options.
- Important symbols/config: `CONFIG_MINIX_FS` is a tristate depending on `BLOCK` and selecting `BUFFER_HEAD`; `CONFIG_MINIX_FS_NATIVE_ENDIAN` and `CONFIG_MINIX_FS_BIG_ENDIAN_16BIT_INDEXED` are derived booleans gated by architecture, indicating on-disk endianness/indexing assumptions.
- Dependencies/integration: controls whether `fs/minix/Makefile` builds `minix.o`; help text documents module name `minix` and cautions about rootfs/module constraints.
- Risks: architecture-specific defaults imply format handling differences outside this snippet; these booleans are ABI-relevant for on-disk interpretation, so mismatches would be severe.
- Study notes: useful anchor when reading Minix code paths that may branch on version/endianness macros defined elsewhere.

## `sources/bpf-next/fs/minix/Makefile`
- Purpose: build recipe for the Minix filesystem object.
- Important symbols/config: `obj-$(CONFIG_MINIX_FS) += minix.o`; composite object `minix-objs := bitmap.o itree_v1.o itree_v2.o namei.o inode.o file.o dir.o`.
- Dependencies/integration: directly tied to `CONFIG_MINIX_FS` from Kconfig. The listed object order shows the local implementation split: bitmap/inode/tree logic plus file and directory operations.
- Risks: none in logic, but this is the manifest of what code participates in the module; missing files in the subset mean behavior is only partially visible.
- Study notes: helpful for understanding that the provided `bitmap.c`, `dir.c`, and `file.c` are only part of Minix FS behavior.

## `sources/bpf-next/fs/minix/bitmap.c`
- Purpose: Minix inode/block bitmap allocation and raw on-disk inode access.
- Important symbols/config: global `bitmap_lock` serializes bitmap mutation. Allocation/free APIs are `minix_new_block()`, `minix_free_block()`, `minix_new_inode()`, `minix_free_inode()`, plus counters `minix_count_free_blocks()` / `minix_count_free_inodes()`. Raw inode accessors are `minix_V1_raw_inode()` and `minix_V2_raw_inode()`.
- Dependencies/integration: uses `struct minix_sb_info` geometry (`s_imap`, `s_zmap`, `s_firstdatazone`, `s_nzones`, `s_ninodes`), buffer heads, bitops, and inode helpers (`new_inode`, `inode_init_owner`, `insert_inode_hash`, `mark_inode_dirty`). `minix_clear_inode()` edits on-disk inode records before bitmap free.
- Risks: block/inode number calculations are sensitive to filesystem geometry; failures log and return rather than hard-failing, so corruption may surface later. Allocation scans linearly through bitmap blocks, which is simple but not scalable.
- Study notes: `count_free()` counts zero bits in 16-bit words and explicitly ignores endianness for that purpose. `minix_new_inode()` reserves inode numbers starting at 1 and returns `-EFSCORRUPTED` if the computed index lands out of range.

## `sources/bpf-next/fs/minix/dir.c`
- Purpose: Minix directory operations over folios/pages, including readdir, lookup, add/delete/set link, empty-dir checks, and creating `.` / `..`.
- Important symbols/config: exported ops are `minix_dir_operations` with `iterate_shared = minix_readdir`. Core helpers are `minix_find_entry()`, `minix_add_link()`, `minix_delete_entry()`, `minix_make_empty()`, `minix_empty_dir()`, `minix_set_link()`, `minix_dotdot()`, and `minix_inode_by_name()`. Layout depends on `sbi->s_dirsize`, `sbi->s_namelen`, and `sbi->s_version` choosing `minix_dirent` vs `minix3_dirent`.
- Dependencies/integration: relies on page-cache/folio helpers, Minix-specific chunk preparation (`minix_prepare_chunk`), and metadata syncing (`minix_handle_dirsync`). It integrates with inode update helpers by marking directory timestamps and dirty state after mutation.
- Risks: directory mutation walks and writes beyond current `i_size` during expansion and depends on page locking for correctness; handling differs subtly between v1/v2 and v3 entry layouts; many helpers return mapped folio memory that callers must release with `folio_release_kmap()`.
- Study notes: `minix_readdir()` and `minix_find_entry()` are the clearest examples of directory layout parsing. `namecompare()` enforces exact-match semantics within fixed-length directory entries.

## `sources/bpf-next/fs/minix/file.c`
- Purpose: regular-file operations and inode attribute updates for Minix FS.
- Important symbols/config: `minix_fsync()` delegates to `mmb_fsync()` over `minix_i(...)->i_metadata_bhs`; `minix_file_operations` wires standard generic read/write/mmap/splice behavior; `minix_setattr()` validates size changes, updates page cache size with `truncate_setsize()`, calls `minix_truncate()`, then copies inode attributes and marks dirty. `minix_file_inode_operations` exports `.setattr` and `.getattr`.
- Dependencies/integration: depends on generic VFS helpers and Minix inode-private metadata. This file is the regular-file counterpart to the directory logic in `dir.c`.
- Risks: truncation path must keep on-disk block mapping and page cache consistent; `setattr_prepare()` and `inode_newsize_ok()` gate correctness, so any Minix-specific invariants must be enforced through those or `minix_truncate()`, which is outside the visible subset.
- Study notes: this file is intentionally thin; most Minix file semantics are delegated to generic helpers or to non-visible code such as `minix_truncate()`.
