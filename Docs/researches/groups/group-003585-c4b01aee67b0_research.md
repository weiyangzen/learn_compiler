## `sources/bpf-next/fs/fs_parser.c`
- **Purpose:** Generic VFS-side parser for filesystem mount/reconfigure parameters. It matches `struct fs_parameter` keys against a `struct fs_parameter_spec` table, performs type conversion, and reports parse results via `struct fs_parse_result`.
- **Important symbols:** `lookup_constant` / `__lookup_constant` resolve named constants; `fs_lookup_key` handles key matching plus `no<flag>` negation; `__fs_parse` is the main dispatcher; `fs_lookup_param` resolves string/filename params to `struct path`; `fs_param_is_*` helpers implement common type validators/converters.
- **Dependencies/config:** Uses `fs_context`, `fs_parser`, `filename_lookup`, user namespace UID/GID helpers, and logging helpers from `internal.h` such as `warn_plog`, `inval_plog`, `errorf`. `CONFIG_VALIDATE_FS_PARSER` enables duplicate-name validation for parser tables.
- **Integration role:** Filesystems provide parameter description tables and converter callbacks; this file provides the shared parsing path used by `vfs_parse_fs_param`-style callers and by mount API syscalls.
- **Risks:** Flag-vs-valued parameter ambiguity is tolerated by returning an alternate match from `fs_lookup_key`; empty-string acceptance depends on `fs_param_can_be_empty`; `fs_param_is_blockdev` is a stub returning success, so real block-device enforcement must happen elsewhere.
- **Study notes:** Follow the lifecycle from syscall-built `struct fs_parameter` to `__fs_parse`, then into per-type helpers. Pay attention to how negated flags and deprecation warnings are surfaced.

## `sources/bpf-next/fs/fs_pin.c`
- **Purpose:** Manages `struct fs_pin` membership in mount/superblock pin lists and coordinates destruction with waiters.
- **Important symbols:** `pin_insert` links a pin into both mount and superblock lists; `pin_remove` unlinks and wakes waiters by setting `done = 1`; `pin_kill` invokes the pin’s `kill` callback or waits for another thread’s kill/removal to complete; `mnt_pin_kill` and `group_pin_kill` repeatedly drain lists.
- **Dependencies/config:** Uses global `pin_lock`, per-pin waitqueue lock, `hlist_*`, RCU read sections, and `real_mount`.
- **Integration role:** Provides the low-level synchronization used when mounts or mount groups need to tear down active pins safely.
- **Risks:** `pin_kill` relies on careful `done` state transitions (`0`, `-1`, `>0`) and mixed RCU/spinlock sequencing; misuse of the callback contract could deadlock or use-after-free.
- **Study notes:** The key detail is that callers loop until the list head disappears; `pin_kill` may drop RCU and sleep while another actor completes removal.

## `sources/bpf-next/fs/fs_struct.c`
- **Purpose:** Implements task `fs_struct` manipulation: root/pwd replacement, cloning, unsharing, and teardown.
- **Important symbols:** `set_fs_root` and `set_fs_pwd` swap paths under `fs->seq`; `chroot_fs_refs` rewrites matching root/pwd references across all tasks; `copy_fs_struct` clones the structure with path refs; `exit_fs` and `free_fs_struct` handle refcounted destruction; `unshare_fs_struct` installs a private copy for the current task.
- **Dependencies/config:** Uses tasklist traversal, `task_lock`, seqlocks, path reference helpers, and slab cache `fs_cachep`.
- **Integration role:** Core process-filesystem-state management used by chroot/unshare/exit paths and by any code that changes cwd/root.
- **Risks:** Global task scan in `chroot_fs_refs` is expensive and locking-sensitive; comments indicate intentional lock elision in `copy_fs_struct`, so correctness depends on broader `fs_struct` semantics.
- **Study notes:** Distinguish path refcounting from `fs_struct->users` refcounting. The seqlock protects path pair consistency, not lifetime by itself.

## `sources/bpf-next/fs/fserror.c`
- **Purpose:** Deferred filesystem error reporting infrastructure for superblocks, with fsnotify fanout and optional filesystem-specific callbacks.
- **Important symbols:** `fserror_mount` / `fserror_unmount` manage `s_pending_errors`; `fserror_report` packages an error event and schedules worker processing; `fserror_worker` calls `sb->s_op->report_error` and emits `FS_ERROR` fsnotify events; `fserror_alloc_event` uses a mempool-backed event allocator.
- **Dependencies/config:** Uses `mempool`, workqueues, `refcount_t`, `fsnotify`, inode refs (`igrab`/`iput`), and `fs_initcall` initialization of `fserror_events_pool`.
- **Integration role:** Lets filesystems report errors from atomic or locked contexts while guaranteeing userspace notification and callback execution later in process context. Unmount waits for queued events to drain.
- **Risks:** Lost-event path logs ratelimited errors when allocation or inode ref acquisition fails; correctness depends on `s_pending_errors` ordering with superblock shutdown and `SB_ACTIVE`.
- **Study notes:** The pending-error counter is intentionally biased by 1 from mount until unmount. That design is central to safe shutdown synchronization.

## `sources/bpf-next/fs/fsopen.c`
- **Purpose:** Implements fd-based mount API syscalls: `fsopen`, `fspick`, and `fsconfig`, plus the anonymous inode file backing for `struct fs_context`.
- **Important symbols:** `fscontext_read` exposes one log message per read; `fscontext_create_fd` wraps a context in an anon-inode fd; `fsopen` creates a mount context for a filesystem type; `fspick` creates a reconfigure context from a mounted root; `vfs_cmd_create` / `vfs_cmd_reconfigure` drive state transitions; `fsconfig` validates userspace arguments, materializes a `struct fs_parameter`, and dispatches to `vfs_fsconfig_locked`.
- **Dependencies/config:** Relies on `fs_context`, parser helpers, `anon_inode_getfd`, path lookup, `may_mount`, LSM hooks (`security_sb_kern_mount`), and mount-state helpers from `mount.h` / `internal.h`.
- **Integration role:** This is the userspace-facing front door for the modern mount API, feeding parsed parameters into filesystem `fs_context` operations and managing the create/reconfigure phase machine.
- **Risks:** Phase enforcement is strict and errors move contexts to failed states; user buffers are size-limited (`256` for keys/strings, `1 MiB` for binary values); values may be “stolen” by subsystems, so cleanup depends on callee-cleared pointers.
- **Study notes:** Track the phase enum changes carefully. The split between parameter-setting commands and terminal commands (`CREATE`, `RECONFIGURE`) is the main control-flow structure.

## `sources/bpf-next/fs/fuse/Kconfig`
- **Purpose:** Build-time feature selection for FUSE, CUSE, virtio-fs, DAX, passthrough, and io-uring transport.
- **Important symbols/configuration:** `FUSE_FS` is the base tristate; `CUSE` and `VIRTIO_FS` depend on it; `FUSE_DAX` depends on `VIRTIO_FS`, `FS_DAX`, and `DAX`; `FUSE_PASSTHROUGH` selects `FS_STACK`; `FUSE_IO_URING` depends on `IO_URING`.
- **Dependencies/config:** `FUSE_FS` selects `FS_POSIX_ACL` and `FS_IOMAP`; `VIRTIO_FS` selects `VIRTIO`; `FUSE_DAX` selects `INTERVAL_TREE`.
- **Integration role:** Determines which source files in `fs/fuse/Makefile` are built and which runtime code paths exist.
- **Risks:** Several advanced features default to `y`; a kernel build can therefore include sizable optional behavior unless explicitly disabled.
- **Study notes:** Map each config symbol directly to object lists in the Makefile and to `#ifdef CONFIG_FUSE_IO_URING` or similar code paths.

## `sources/bpf-next/fs/fuse/Makefile`
- **Purpose:** Defines FUSE-related object composition for the kernel build.
- **Important symbols/configuration:** `obj-$(CONFIG_FUSE_FS) += fuse.o`, `obj-$(CONFIG_CUSE) += cuse.o`, `obj-$(CONFIG_VIRTIO_FS) += virtiofs.o`; feature-gated additions include `dax.o`, `passthrough.o`, `backing.o`, `sysctl.o`, and `dev_uring.o`.
- **Dependencies/config:** `ccflags-y = -I$(src)` ensures trace event headers resolve locally. `trace.o` is deliberately first in `fuse-y`.
- **Integration role:** Encodes the link-time shape of the FUSE subsystem and its optional transports/features.
- **Risks:** Ordering note on `trace.o` implies earlier detection of ftrace issues; optional objects materially alter available ioctl/transport/DAX behavior.
- **Study notes:** Use this file as the index for the subsystem: it shows which compilation units are core versus feature-specific.

## `sources/bpf-next/fs/fuse/acl.c`
- **Purpose:** FUSE POSIX ACL get/set support via xattr round-trips to the userspace daemon.
- **Important symbols:** `__fuse_get_acl` fetches ACL xattrs and decodes them with `posix_acl_from_xattr`; `fuse_no_acl` blocks ACL handling for older daemons in non-init user namespaces; `fuse_get_acl` and `fuse_get_inode_acl` serve VFS ACL lookups; `fuse_set_acl` encodes ACLs with `posix_acl_to_xattr` and sends them through `fuse_setxattr`/`fuse_removexattr`.
- **Dependencies/config:** Depends on `fuse_getxattr`, `fuse_setxattr`, `fuse_removexattr`, ACL xattr helpers, namespace-aware ACL conversion, and inode attr invalidation helpers.
- **Integration role:** Bridges VFS ACL APIs to daemon-supported xattrs while preserving backwards compatibility for old FUSE servers.
- **Risks:** Semantics intentionally vary based on `fc->posix_acl`; some older daemons may store ACL xattrs without VFS permission enforcement. Size is capped at `PAGE_SIZE`.
- **Study notes:** The compatibility split between “ACLs exist as xattrs” and “kernel enforces POSIX ACL behavior” is the core nuance here.

## `sources/bpf-next/fs/fuse/backing.c`
- **Purpose:** Manages passthrough backing files that allow selected FUSE operations to bypass the daemon and operate directly on kernel `struct file` objects.
- **Important symbols:** `fuse_backing_get` / `fuse_backing_put` refcount `struct fuse_backing`; `fuse_backing_files_init` / `free` manage the per-connection `idr`; `fuse_backing_open` validates an fd, stack depth, and capability before storing a backing file and credentials; `fuse_backing_close` removes an id; `fuse_backing_lookup` resolves ids under RCU.
- **Dependencies/config:** Requires `CONFIG_FUSE_PASSTHROUGH` at call sites, uses `idr`, `prepare_creds`, `fget_raw`/`fput`, superblock stack-depth checks, and `CAP_SYS_ADMIN`.
- **Integration role:** Provides the bookkeeping for userspace-issued `BACKING_OPEN/CLOSE` ioctls handled in `dev.c`.
- **Risks:** Currently admin-only; comments note visibility/lsof limitations. Regular files only; directories reject with `-EISDIR`. Stack-depth loop prevention is critical for layered filesystems.
- **Study notes:** Focus on lifecycle: ioctl -> backing id allocation -> lookup by request handlers elsewhere -> refcounted cleanup.

## `sources/bpf-next/fs/fuse/control.c`
- **Purpose:** Implements the `fusectl` pseudo-filesystem that exposes per-connection control files such as `waiting`, `abort`, `max_background`, and `congestion_threshold`.
- **Important symbols:** `fuse_ctl_add_conn` creates a per-connection directory and files; file ops like `fuse_conn_abort_write`, `fuse_conn_waiting_read`, `fuse_conn_max_background_write`, and `fuse_conn_congestion_threshold_write` expose control/state; `fuse_ctl_fill_super` builds the singleton filesystem instance.
- **Dependencies/config:** Uses `simple_fill_super`, `get_tree_single`, dentry/inode helpers, `fuse_mutex`, global `fuse_conn_list`, and mount API `fs_context` ops.
- **Integration role:** Operational/debug control surface for running FUSE connections, updated when connections appear or disappear.
- **Risks:** Singleton superblock guarded by `fuse_mutex`; writes enforce limits and privilege checks, but stale dentries are handled by nulling `i_private`, so readers must tolerate disappearing connections.
- **Study notes:** This is purely control-plane code; it does not transport FUSE requests, but it mutates scheduling knobs consumed by request machinery in `dev.c`.

## `sources/bpf-next/fs/fuse/cuse.c`
- **Purpose:** Implements CUSE, allowing userland to present character devices through FUSE-like request handling.
- **Important symbols:** `struct cuse_conn` combines `fuse_conn`, dummy `fuse_mount`, `cdev`, and `device`; frontend file ops (`cuse_open`, `cuse_read_iter`, `cuse_write_iter`, `cuse_file_ioctl`) proxy device operations into FUSE; `cuse_parse_devinfo` parses init reply metadata; `cuse_process_init_reply` registers chrdev/devfs objects; `cuse_channel_open` starts a new CUSE server session on `/dev/cuse`.
- **Dependencies/config:** Uses standard char-device infrastructure, miscdevice `/dev/cuse`, class/sysfs attributes, FUSE device backend (`fuse_dev_*`), and the CUSE init protocol.
- **Integration role:** Reuses core FUSE request transport to back character devices instead of mounted filesystems.
- **Risks:** Device lifetime is tied to the open “channel”; init reply parsing mutates packed strings and requires a valid `DEVNAME`; uniqueness checks for device names are manual under `cuse_lock`.
- **Study notes:** The top-of-file overview is valuable: “channel” is the FUSE server connection, and closing it triggers full device teardown.

## `sources/bpf-next/fs/fuse/dax.c`
- **Purpose:** Implements FUSE DAX support, mapping host page cache/direct-access memory into guest/kernel address space and managing a reusable pool of window mappings.
- **Important symbols:** `struct fuse_dax_mapping`, `struct fuse_inode_dax`, and `struct fuse_conn_dax` hold per-range, per-inode, and per-connection state; `fuse_iomap_begin/end` back DAX read/write/fault paths; `fuse_setup_one_mapping` and `fuse_send_removemapping` talk to the daemon; reclaim paths include `alloc_dax_mapping_reclaim`, `inode_inline_reclaim_one_dmap`, `try_to_free_dmap_chunks`, and delayed worker `fuse_dax_free_mem_worker`; `fuse_dax_mmap`, `fuse_dax_read_iter`, and `fuse_dax_write_iter` expose VFS entry points.
- **Dependencies/config:** Requires `CONFIG_FUSE_DAX`, `iomap`, `dax`, interval trees, invalidate locks, workqueues, and FUSE opcodes `FUSE_SETUPMAPPING` / `FUSE_REMOVEMAPPING`.
- **Integration role:** This is the performance-critical optional data path for virtio-fs/FUSE DAX, integrating with page faults, mmap, read/write, inode eviction, and daemon-managed memory windows.
- **Risks:** Concurrency is complex: interval-tree state, mapping invalidate locks, DAX layout breaking, refcounted live mappings, and background reclaim all interact. There are many retry/EAGAIN paths and several comments about deadlock avoidance.
- **Study notes:** Study in layers: pool allocation/reclaim, per-inode tree lookup, iomap hooks, then fault/write/mmap entry points. The distinction between free ranges and busy ranges is central.

## `sources/bpf-next/fs/fuse/dev.c`
- **Purpose:** Core `/dev/fuse` transport implementation: request allocation, queueing, read-side delivery to the daemon, write-side reply handling, notifications, aborts, polling, splice support, and connection lifecycle.
- **Important symbols:** Request lifecycle centers on `fuse_req`, `fuse_get_req`, `fuse_request_end`, `__fuse_simple_request`, and `fuse_simple_background`; queueing uses `fuse_iqueue` and per-device `fuse_pqueue`; `fuse_dev_do_read` sends requests/forgets/interrupts to userspace; `fuse_dev_do_write` consumes replies and notifications; `fuse_abort_conn` is the global teardown path; ioctl handlers provide clone, backing-file, and sync-init operations.
- **Dependencies/config:** Depends on many FUSE internals, tracepoints, splice/pipe APIs, mm/pagecache helpers, signal/waitqueue primitives, miscdevice registration, and optional io-uring helpers from `dev_uring.c`.
- **Integration role:** This is the central message bus between kernel VFS/FUSE logic and userspace daemons. Most other FUSE files eventually route requests or notifications through here.
- **Risks:** Heavy concurrency and state-flag coupling (`FR_*` bits) make correctness subtle. Abort behavior spans multiple queues and lock domains. Reply matching relies on `unique` IDs and hashed processing queues.
- **Study notes:** Start with the request lifecycle: allocation -> queue -> `/dev/fuse` read -> userspace -> `/dev/fuse` write -> completion. Then study special cases: interrupts, forget batching, notifications, background throttling, abort.

## `sources/bpf-next/fs/fuse/dev_uring.c`
- **Purpose:** Alternative FUSE userspace transport over `io_uring`, using registered ring entries instead of read/write on `/dev/fuse`.
- **Important symbols:** Module parameter `enable_uring`; `fuse_uring_cmd` handles `FUSE_IO_URING_CMD_REGISTER` and `FUSE_IO_URING_CMD_COMMIT_AND_FETCH`; ring structures are managed by `fuse_uring_create`, `fuse_uring_create_queue`, and `fuse_uring_create_ring_ent`; request movement uses `fuse_uring_queue_fuse_req`, `fuse_uring_queue_bq_req`, `fuse_uring_send_next_to_ring`, and `fuse_uring_commit`; teardown/abort logic includes `fuse_uring_abort_end_requests`, `fuse_uring_stop_queues`, and async stop work.
- **Dependencies/config:** Built under `CONFIG_FUSE_IO_URING`; uses `io_uring_cmd`, task work completion, user iov imports, per-CPU queue selection, and shared FUSE request infrastructure.
- **Integration role:** Replaces the `fuse_iqueue_ops.send_req` path when the ring is fully registered and marked ready, while still falling back to classic mechanisms for forgets/interrupts.
- **Risks:** State machine for `enum fuse_ring_req_state` is intricate, and teardown handles cancel races explicitly because entries may be directly referenced by io-uring cancellation paths. Notifications over io-uring are explicitly unsupported here.
- **Study notes:** Compare this file directly against `dev.c`: register corresponds roughly to “daemon ready to receive”, commit/fetch combines reply submission and next-request fetch, and readiness flips `fiq->ops` to io-uring mode.

## `sources/bpf-next/fs/fuse/dev_uring_i.h`
- **Purpose:** Internal declarations and lightweight helpers for the io-uring transport.
- **Important symbols:** `enum fuse_ring_req_state` defines entry state transitions; `struct fuse_ring_ent`, `struct fuse_ring_queue`, and `struct fuse_ring` define the in-kernel ring topology; inline helpers expose `fuse_uring_abort`, `fuse_uring_wait_stopped_queues`, and `fuse_uring_ready`.
- **Dependencies/config:** Under `CONFIG_FUSE_IO_URING` it includes full type/function declarations; otherwise it compiles to no-op stubs so the rest of FUSE can call these helpers unconditionally.
- **Integration role:** Shared contract between `dev.c`, `dev_uring.c`, and broader FUSE connection code.
- **Risks:** The header embeds important behavior in inline teardown/readiness helpers; incorrect assumptions about stubbed-out behavior in non-io-uring builds would cause feature skew.
- **Study notes:** This file is the compact map of the io-uring subsystem’s data model. Read it before `dev_uring.c` to understand queue/entry ownership and stop semantics.
