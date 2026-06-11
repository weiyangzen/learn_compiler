## `sources/bpf-next/fs/open.c`
- Purpose: core VFS/open-path syscall implementation for truncate, fallocate, access/chdir/chroot, chmod/chown, file open/close, and helpers that bridge syscall argument parsing to filesystem `inode_operations`/`file_operations`.
- Important symbols: `do_truncate()`, `vfs_truncate()`, `do_ftruncate()`, `vfs_fallocate()`, `do_faccessat()`, `chmod_common()`, `chown_common()`, `do_dentry_open()`, `vfs_open()`, `build_open_how()`, `build_open_flags()`, `do_sys_openat2()`, `filp_close()`, `generic_file_open()`, `nonseekable_open()`, `stream_open()`.
- Dependencies: heavily tied to VFS/LSM/path lookup machinery such as `filename_lookup()`, `notify_change()`, `inode_permission()`, `security_*` hooks, `fsnotify_*`, mount write accounting, leases/delegations, and file descriptor helper macros (`CLASS`, `FD_ADD`).
- Integration role: normalizes open/truncate semantics before filesystem-specific callbacks run; this is the common enforcement point for flag validation, credential override for `access(2)`, fsnotify symmetry, write-access accounting, and compat syscall entrypoints.
- Risks: subtle correctness depends on lock/write-ordering and flag canonicalization; examples include `O_PATH` special handling, `RESOLVE_*` constraints in `openat2`, append/immutable/swapfile restrictions, retry-on-ESTALE loops, and correct symmetry between `fsnotify_open()` and later close paths.
- Study notes: `do_dentry_open()` is the main open lifecycle hub; `build_open_flags()` is the central parser for `open_how`; truncate/chmod/chown helpers show the standard Linux pattern of `mnt_want_write` + inode locking + LSM + `notify_change`.

## `sources/bpf-next/fs/openpromfs/Makefile`
- Purpose: build glue for the Sun OpenPROM pseudo-filesystem.
- Important symbols/config: `obj-$(CONFIG_SUN_OPENPROMFS) += openpromfs.o`, `openpromfs-objs := inode.o`.
- Dependencies: controlled by `CONFIG_SUN_OPENPROMFS`; only `inode.c` is compiled into the module/object.
- Integration role: declares this filesystem as a single-object implementation with no extra helper translation units.
- Risks: none in logic; build coverage is entirely config-gated.
- Study notes: useful as the minimal build map for locating all implementation in `inode.c`.

## `sources/bpf-next/fs/openpromfs/inode.c`
- Purpose: implements `openpromfs`, a read-mostly pseudo-filesystem exposing OpenPROM device tree nodes as directories and properties as files.
- Important symbols: `op_inode_info`, `openpromfs_lookup()`, `openpromfs_readdir()`, `property_show()`, `openprom_fill_super()`, `openpromfs_get_tree()`, `openprom_fs_type`.
- Dependencies: uses OF/OpenPROM structures (`device_node`, `property`, `of_find_node_by_path`, `kbasename`, `of_node_name_eq`) and generic seqfs/superblock helpers (`seq_open`, `simple_statfs`, `get_tree_single`, `kill_anon_super`).
- Integration role: maps firmware tree topology to VFS objects, with `unique_id` values becoming inode numbers and a custom inode cache (`op_inode_cachep`) holding either node or property payloads.
- Risks: global `op_mutex` serializes directory/property traversal; property formatting assumes stable property buffers and prints raw 32-bit words via casts; `"security-password"` handling exposes a writeable mode bit but no write op exists in this file.
- Study notes: `property_show()` decides between printable string concatenation and hex formatting; `openpromfs_lookup()` lazily initializes inode contents on `I_NEW`; root inode is wired to `/` from the firmware tree.

## `sources/bpf-next/fs/orangefs/Kconfig`
- Purpose: Kconfig entry for enabling OrangeFS support.
- Important symbols/config: `config ORANGEFS_FS`, `tristate`, `select FS_POSIX_ACL`.
- Dependencies: selecting the filesystem also forces POSIX ACL support in the kernel build.
- Integration role: top-level build-time switch for the entire OrangeFS subtree.
- Risks: ACL support is mandatory when enabled, so OrangeFS code assumes ACL helpers are present.
- Study notes: help text identifies OrangeFS as a parallel filesystem for high-end computing systems.

## `sources/bpf-next/fs/orangefs/Makefile`
- Purpose: build manifest for the OrangeFS kernel module.
- Important symbols/config: `obj-$(CONFIG_ORANGEFS_FS) += orangefs.o`; `orangefs-objs := ...`.
- Dependencies: lists all compiled translation units, including VFS glue, userspace request device, debugfs/sysfs, xattr/ACL, directory/file/inode ops, and waitqueue/bufmap support.
- Integration role: defines OrangeFS as a monolithic module built from many subsystem-specific objects.
- Risks: object ordering is mostly informational, but this file is the quickest map of subsystem boundaries.
- Study notes: the visible subset covers core data path/control path pieces but references other units such as `protocol.h`, `orangefs-utils.c`, `super.c`, `waitqueue.c`, and `xattr.c`.

## `sources/bpf-next/fs/orangefs/acl.c`
- Purpose: OrangeFS POSIX ACL bridge using xattrs as backing storage.
- Important symbols: `orangefs_get_acl()`, `__orangefs_set_acl()`, `orangefs_set_acl()`.
- Dependencies: VFS ACL conversion helpers (`posix_acl_from_xattr`, `posix_acl_to_xattr`, `posix_acl_update_mode`, `set_cached_acl`) and OrangeFS xattr RPC helpers (`orangefs_inode_getxattr`, `orangefs_inode_setxattr`, `__orangefs_setattr_mode`).
- Integration role: plugs into inode ops so ACL reads/writes are translated to `system.posix_acl_*` xattrs and mode changes are synchronized when access ACLs can be represented in `i_mode`.
- Risks: `orangefs_get_acl()` allocates max xattr size instead of probing exact length; server `-ENOSYS` is treated as “no ACL” rather than hard failure; mode propagation after ACL changes depends on separate setattr RPC.
- Study notes: the key semantic detail is that access ACL updates may null out `acl` and instead require pushing a new mode to the server.

## `sources/bpf-next/fs/orangefs/dcache.c`
- Purpose: dentry revalidation for OrangeFS, keeping cached positive and negative dentries coherent with the userspace-backed server state.
- Important symbols: `orangefs_revalidate_lookup()`, `orangefs_d_revalidate()`, `orangefs_dentry_operations`.
- Dependencies: OrangeFS op allocation/service path (`op_alloc`, `service_operation`, `match_handle`, `orangefs_inode_check_changed`) and VFS dentry timeout state via `dentry->d_fsdata`.
- Integration role: provides timeout-based validation for path lookup results, with cheap fast-path until timeout expiry and server lookup/getattr checks afterward.
- Risks: negative dentry logic is subtle; only `-ENOENT` preserves a negative dentry. `LOOKUP_RCU` is explicitly unsupported (`-ECHILD`). Root handle dentries skip lookup validation entirely.
- Study notes: revalidation is two-stage for positive dentries: confirm name still resolves to same handle, then call `orangefs_inode_check_changed()` to validate inode attributes.

## `sources/bpf-next/fs/orangefs/devorangefs-req.c`
- Purpose: character device `/dev/pvfs2-req` implementing the kernel/userspace request-response transport for OrangeFS operations.
- Important symbols: `orangefs_devreq_read()`, `orangefs_devreq_write_iter()`, `orangefs_devreq_ioctl()`, `orangefs_devreq_open()`, `orangefs_devreq_release()`, `orangefs_dev_init()`, `orangefs_dev_cleanup()`, `orangefs_userspace_version`.
- Dependencies: OrangeFS global request list and in-progress hash table, shared bufmap subsystem, mount/remount tracking, debugfs helpers, ioctl protocol constants from `orangefs-dev-proto.h`, and many op state helpers.
- Integration role: this is the control-plane ABI between kernel module and userspace daemon. Reads hand queued upcalls to userspace; writes match downcalls by tag and wake the waiting kernel op; ioctls negotiate sizes/magic, initialize bufmap, and trigger remount/debug operations.
- Risks: single-opener enforcement via `open_access_count` is strict; protocol version/magic mismatches hard-fail; read/write require exact framing sizes; trailer handling is specialized to `READDIR`; failure paths must requeue or purge ops correctly to avoid stranded waiters.
- Study notes: the `read()` side serializes `version + magic + tag + upcall`, then moves the op from request list to “in progress”; the `write_iter()` side removes the op from the hash table, copies a `downcall`, optionally a trailer, then marks the op serviced.

## `sources/bpf-next/fs/orangefs/dir.c`
- Purpose: OrangeFS directory enumeration with incremental, token-based readdir data streamed from userspace and cached in per-file linked “parts”.
- Important symbols: `struct orangefs_dir`, `do_readdir()`, `parse_readdir()`, `orangefs_dir_more()`, `fill_from_part()`, `orangefs_dir_iterate()`, `orangefs_dir_llseek()`.
- Dependencies: `READDIR` op protocol, bufmap readdir slot allocator, `struct orangefs_readdir_response_s` trailer header from `downcall.h`, VFS `dir_context` emission helpers.
- Integration role: translates OrangeFS readdir trailers into VFS directory entries while preserving resumable offsets. `ctx->pos` encodes part number plus byte offset within part.
- Risks: parser trusts trailer encoding layout and returns `-EIO` on malformed offsets/data; linked parts can accumulate until release or seek-backward reset; llseek invalidation resets cached parts only for absolute seeks before current end marker.
- Study notes: part zero is synthetic for `.` and `..`; actual server data starts at position `1 << PART_SHIFT`. The code is worth studying for custom directory offset encoding.

## `sources/bpf-next/fs/orangefs/downcall.h`
- Purpose: kernel-side definitions of userspace-to-kernel response payloads (“downcalls”) for OrangeFS operations.
- Important symbols: `struct orangefs_downcall_s`, per-op response structs like `orangefs_io_response`, `orangefs_getattr_response`, `orangefs_listxattr_response`, and `orangefs_readdir_response_s`.
- Dependencies: shared OrangeFS protocol types such as `orangefs_object_kref`, `ORANGEFS_sys_attr_s`, `ORANGEFS_MAX_XATTR_*`, `orangefs_khandle`.
- Integration role: ABI contract consumed by `/dev/pvfs2-req` write path and by higher-level VFS handlers after `service_operation()`.
- Risks: `trailer_buf` is a kernel pointer inside the struct, so the transport cannot blindly mirror this structure cross-ABI without higher-level framing awareness; comments note readdir trailer lives outside the base downcall.
- Study notes: `orangefs_readdir_response_s` header precedes encoded dirents described in `dir.c`, making those two files tightly coupled.

## `sources/bpf-next/fs/orangefs/file.c`
- Purpose: regular-file VFS operations, direct/shared-memory I/O submission, page-cache revalidation, mmap faulting, fsync, flush, and advisory lock support.
- Important symbols: `wait_for_direct_io()`, `orangefs_revalidate_mapping()`, `orangefs_file_read_iter()`, `orangefs_file_write_iter()`, `orangefs_fault()`, `orangefs_file_mmap_prepare()`, `orangefs_fsync()`, `orangefs_lock()`, `orangefs_file_operations`.
- Dependencies: OrangeFS op scheduler, bufmap shared memory copy helpers, page cache/MM helpers, `orangefs_inode_getattr()`, `orangefs_cancel_op_in_progress()`, and feature flag `ORANGEFS_FEATURE_READAHEAD`.
- Integration role: data-path bridge from VFS iterators and mmap into userspace-daemon I/O requests. It also hides OrangeFS’s lack of server-side open semantics by overriding request credentials to root when the VFS has already authorized access.
- Risks: retry-after-purge logic for shared memory is complex; EINTR handling intentionally returns partial writes in some states; cached mapping invalidation is time-based and synchronized with a custom bitlock; `flush()` intentionally omits server fsync on close.
- Study notes: `wait_for_direct_io()` is the key path. It allocates a bufmap slot, copies write data in, issues `service_operation()`, retries on client restart, and copies read data back out.

## `sources/bpf-next/fs/orangefs/inode.c`
- Purpose: inode/address-space implementation for OrangeFS, including writeback, buffered/direct I/O cache interaction, setattr/getattr/permission logic, and inode instantiation.
- Important symbols: `orangefs_writepages()`, `orangefs_readahead()`, `orangefs_read_folio()`, `orangefs_write_begin()/write_end()`, `orangefs_direct_IO()`, `orangefs_page_mkwrite()`, `orangefs_setattr()`, `orangefs_getattr()`, `orangefs_iget()`, `orangefs_new_inode()`.
- Dependencies: OrangeFS direct I/O helper from `file.c`, ACL/xattr helpers, inode cache/ref mapping, Linux folio/page-cache APIs, and server getattr/setattr/truncate RPCs.
- Integration role: maintains page-cache coherency while tracking per-folio write ownership/ranges (`orangefs_write_range`), maps OrangeFS object references to VFS inodes, and wires proper inode/file ops based on server mode.
- Risks: writeback logic depends on folio private metadata being correct; invalidate/launder paths have several WARN/BUG sites for unexpected dirty/private states; truncate changes local page cache before server RPC success; direct I/O and buffered I/O coexist through custom aops.
- Study notes: `orangefs_write_range` is central for delayed writeback semantics and ownership tracking. `orangefs_iget()` uses `iget5_locked()` keyed by handle-derived hash plus explicit ref comparison.

## `sources/bpf-next/fs/orangefs/namei.c`
- Purpose: directory inode operations for create/lookup/unlink/symlink/mkdir/rename.
- Important symbols: `orangefs_create()`, `orangefs_lookup()`, `orangefs_unlink()`, `orangefs_symlink()`, `orangefs_mkdir()`, `orangefs_rename()`, `orangefs_dir_inode_operations`.
- Dependencies: OrangeFS operation protocol (`CREATE`, `LOOKUP`, `REMOVE`, `SYMLINK`, `MKDIR`, `RENAME`), inode constructors (`orangefs_new_inode`, `orangefs_iget`), and parent timestamp updates through `__orangefs_setattr()`.
- Integration role: translates VFS namespace mutations into OrangeFS RPCs and then populates/attaches VFS inodes and dentries.
- Risks: `orangefs_mkdir()` returns `ERR_PTR(ret)` at the end, which looks suspicious because success path sets `ret` to 0 only indirectly and the function signature expects a dentry pointer; worth verifying against caller expectations. Parent `nlink` is intentionally not maintained for directories.
- Study notes: lookup always goes to the server even when create intent might exist, to preserve correctness around `O_EXCL` and existing entries.

## `sources/bpf-next/fs/orangefs/orangefs-bufmap.c`
- Purpose: shared-memory buffer map manager used for OrangeFS bulk I/O and readdir slot allocation, including user-page pinning, folio grouping, slot accounting, and iterator copy routines.
- Important symbols: slot-map helpers `install()/get()/put()/run_down()`, `orangefs_bufmap_initialize()`, `orangefs_bufmap_finalize()`, `orangefs_bufmap_run_down()`, `orangefs_bufmap_copy_from_iovec()`, `orangefs_bufmap_copy_to_iovec()`.
- Dependencies: userspace-provided `ORANGEFS_dev_map_desc`, page pinning (`pin_user_pages_fast`), folio APIs, wait queues/timeouts, and global transport lifecycle from `devorangefs-req.c`.
- Integration role: establishes the kernel view of the daemon’s shared memory region, then hands out descriptor indices for file I/O and readdir operations.
- Risks: lifetime/state transitions are tricky. `mark_killed()` and `run_down()` coordinate teardown using signed counter states; copy helpers assume `__orangefs_bufmap` remains valid while active; descriptor-to-folio layout must match the mapped user pages exactly.
- Study notes: optimized fast path handles the common “two 2 MiB folios per 4 MiB descriptor” case. Otherwise each descriptor stores an array of folio pointers plus per-folio offsets.

## `sources/bpf-next/fs/orangefs/orangefs-bufmap.h`
- Purpose: public interface for the bufmap subsystem.
- Important symbols: initialization/finalization APIs, slot get/put APIs, and iov iterator copy helpers.
- Dependencies: consumers in file I/O, readdir, and device request code.
- Integration role: narrow abstraction boundary over shared-memory buffer management.
- Risks: header exposes no ownership/threading semantics; callers must know lifecycle constraints from implementation.
- Study notes: readdir uses a separate slot namespace from normal read/write bufmap slots.

## `sources/bpf-next/fs/orangefs/orangefs-cache.c`
- Purpose: caches and allocators for OrangeFS kernel operations plus tag generation and debug naming.
- Important symbols: `op_cache_initialize()`, `op_cache_finalize()`, `op_alloc()`, `op_release()`, `orangefs_new_tag()`, `get_opname_string()`.
- Dependencies: slab allocator with usercopy whitelist, global current credentials, op type constants from protocol headers.
- Integration role: every OrangeFS RPC starts from `op_alloc()`, which zero-initializes, assigns a unique tag, default credentials, list state, and completion object.
- Risks: `get_opname_string()` is manual and must be kept in sync with protocol op codes; tag counter wraps from `0` back to `100`.
- Study notes: `kmem_cache_create_usercopy()` deliberately allows copying the tag-through-upcall region, matching `/dev/pvfs2-req` transport behavior.

## `sources/bpf-next/fs/orangefs/orangefs-debug.h`
- Purpose: defines OrangeFS kernel debug mask bits for `gossip_*` logging.
- Important symbols/config: `GOSSIP_*_DEBUG` flags, `GOSSIP_MAX_NR`, `GOSSIP_MAX_DEBUG`.
- Dependencies: shared by kernel module code and potentially userspace builds via conditional includes.
- Integration role: canonical mask namespace used by debugfs/sysfs and logging sites across OrangeFS sources.
- Risks: `GOSSIP_MAX_NR` is fixed at 16, so new categories require coordinated expansion.
- Study notes: categories map directly to subsystem names like `inode`, `file`, `bufmap`, `debugfs`, `sysfs`.

## `sources/bpf-next/fs/orangefs/orangefs-debugfs.c`
- Purpose: debugfs control surface for OrangeFS kernel/client debug masks and keyword help text.
- Important symbols: `orangefs_debugfs_init()`, `orangefs_prepare_debugfs_help_string()`, `orangefs_debug_write()`, `orangefs_debugfs_new_client_mask()`, `orangefs_debugfs_new_client_string()`, `orangefs_debugfs_new_debug()`.
- Dependencies: debugfs, seq_file, OrangeFS `PARAM` ops for pushing client mask changes, and debug mask definitions from `orangefs-debug.h`.
- Integration role: exposes `/sys/kernel/debug/orangefs/{debug-help,kernel-debug,client-debug}` and converts between human keyword lists and bitmasks for both kernel and userspace daemon logging.
- Risks: client keyword tables are learned dynamically from userspace and only initialized after the client starts; string parsing is permissive and silently ignores unknown tokens; shared state uses coarse mutexes and global buffers.
- Study notes: kernel and client masks are handled differently: kernel mask is local state, client mask update requires a service operation carrying two 64-bit mask values.

## `sources/bpf-next/fs/orangefs/orangefs-debugfs.h`
- Purpose: header for OrangeFS debugfs entrypoints.
- Important symbols: init/cleanup and three “new client/kernel debug info” ingestion helpers.
- Dependencies: included by module/device code.
- Integration role: keeps debugfs subsystem externally callable without exposing its internals.
- Risks: minimal; semantics depend on corresponding `.c`.
- Study notes: `orangefs_debugfs_new_client_string()` is the hook that upgrades the help text once userspace provides its keyword table.

## `sources/bpf-next/fs/orangefs/orangefs-dev-proto.h`
- Purpose: shared protocol constants for OrangeFS kernel/userspace device communication.
- Important symbols/config: `ORANGEFS_VFS_OP_*` op codes, `ORANGEFS_FEATURE_READAHEAD`, `ORANGEFS_MAX_DEBUG_STRING_LEN`, `ORANGEFS_MAX_DIRENT_COUNT_READDIR`, and inclusion of `upcall.h`/`downcall.h`.
- Dependencies: consumed everywhere protocol framing or op typing matters.
- Integration role: central ABI identifier set used by `/dev/pvfs2-req`, op allocators, and service logic.
- Risks: op codes and struct layouts must stay synchronized with userspace daemon; comments emphasize multiples-of-8 sizing for 32/64-bit cleanliness.
- Study notes: `READDIRPLUS` and `FEATURES` codes exist even though their handlers are not shown in this subset.

## `sources/bpf-next/fs/orangefs/orangefs-kernel.h`
- Purpose: main OrangeFS internal API header, defining core structs, globals, inline helpers, macros, and cross-file declarations.
- Important symbols: `struct orangefs_kernel_op_s`, `struct orangefs_inode_s`, `struct orangefs_sb_info_s`, `struct orangefs_write_range`, state macros like `set_op_state_*`, helpers like `ORANGEFS_I()`, `orangefs_khandle_to_ino()`, `orangefs_set_timeout()`, and many externs.
- Dependencies: nearly every OrangeFS source includes this; it also pulls in many kernel headers and `orangefs-dev-proto.h`.
- Integration role: establishes the module’s shared vocabulary: op lifecycle, inode/sb private state, feature/config globals, service-operation flags, and function declarations across translation units.
- Risks: this header carries a lot of mutable global contract; incorrect understanding of op-state transitions, timeouts, or handle hashing will break multiple subsystems.
- Study notes: `orangefs_khandle_to_ino()` is not identity-preserving; it is a hash-like fold of the 16-byte handle into `ino_t`, so inode identity relies on the `orangefs_test_inode()` comparator, not the hash alone.

## `sources/bpf-next/fs/orangefs/orangefs-mod.c`
- Purpose: module init/exit and top-level OrangeFS subsystem wiring.
- Important symbols: `orangefs_init()`, `orangefs_exit()`, `purge_inprogress_ops()`, globals such as `orangefs_stats`, `hash_table_size`, timeout tunables, `orangefs_request_mutex`, request list/hash table storage, and `orangefs_fs_type`.
- Dependencies: op/inode caches, fsid key table, debugfs/sysfs, device request transport, filesystem registration.
- Integration role: bootstraps the module, allocates the in-progress op hash table, exposes module parameters, and tears everything down in reverse order.
- Risks: startup/teardown ordering matters because multiple subsystems share global state; `purge_inprogress_ops()` marks ops purged under the hash-table lock and relies on downstream completion handling to unwind safely.
- Study notes: the OrangeFS filesystem name is `"pvfs2"` at mount time even though the module is named OrangeFS.

## `sources/bpf-next/fs/orangefs/orangefs-sysfs.c`
- Purpose: sysfs control/telemetry surface under `/sys/fs/orangefs`, including tunables, perf counters, cache settings, and simple read/write stats.
- Important symbols: `orangefs_sysfs_init()`, `orangefs_sysfs_exit()`, `orangefs_attr_show()/store()`, `sysfs_int_show()/store()`, `sysfs_service_op_show()/store()`, many `orangefs_attribute` instances and `kobj_type`s.
- Dependencies: kobject/sysfs framework, OrangeFS `PARAM` and `PERF_COUNT` service operations, feature flag `ORANGEFS_FEATURE_READAHEAD`, daemon liveness checks.
- Integration role: administrative interface for runtime knobs like op timeout, dcache/getattr/page-cache timeouts, readahead settings, and userspace-managed cache/perf parameters.
- Risks: many request paths return `-EINVAL` on both validation and transport failures, which hides detail; object creation is manual and repetitive; unsupported readahead settings are rejected when the feature bit is absent.
- Study notes: top-level integer stats (`reads`, `writes`) are kernel-local, while most deeper cache/perf attributes are pass-through RPCs to the userspace daemon.

## `sources/bpf-next/fs/orangefs/orangefs-sysfs.h`
- Purpose: header for sysfs subsystem lifecycle entrypoints.
- Important symbols: `orangefs_sysfs_init()`, `orangefs_sysfs_exit()`.
- Dependencies: used by module init/exit.
- Integration role: minimal public interface for bringing up and tearing down `/sys/fs/orangefs`.
- Risks: none in the header itself.
- Study notes: all attribute definitions and logic live entirely in `orangefs-sysfs.c`.
