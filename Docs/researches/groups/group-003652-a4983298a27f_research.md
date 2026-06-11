## `sources/bpf-next/fs/pipe.c`
- Purpose: core pipe/FIFO implementation for anonymous pipes and named FIFOs, covering allocation, read/write paths, polling, `fcntl(F_{GET,SET}PIPE_SZ)`, ioctls, open/release, and pipefs registration.
- Important symbols: `anon_pipe_read()`, `anon_pipe_write()`, `fifo_open()`, `pipe_poll()`, `pipe_fcntl()`, `alloc_pipe_info()`, `pipe_resize_ring()`, `pipe_set_size()`, `create_pipe_files()`, `do_pipe_flags()`. Buffer ops are split between `anon_pipe_buf_ops` and generic helpers like `generic_pipe_buf_try_steal()`.
- Configuration/limits: `PIPE_MIN_DEF_BUFFERS`, runtime sysctls `pipe-max-size`, `pipe-user-pages-hard`, `pipe-user-pages-soft`; optional `CONFIG_WATCH_QUEUE`, `CONFIG_SYSCTL`, `CONFIG_PROVE_LOCKING`. Anonymous notification pipes reject normal writes with `-EXDEV`.
- Dependencies: heavy use of `struct pipe_inode_info`, `struct pipe_buffer`, page allocation/accounting, waitqueues, `fasync`, poll bits, watch queue helpers, and per-user buffer accounting via `user->pipe_bufs`.
- Integration role: this is the VFS-facing backend behind `pipe()`/`pipe2()`, FIFO opens, and the internal pseudo-filesystem `pipefs`; it also exposes exported helpers used by splice/tee-like users of `pipe_buffer`.
- Risks: concurrency is subtle around `head/tail`, mutex vs `rd_wait.lock`, and wakeup ordering; partial writes/reads interact with packet mode and nonblocking semantics; resizing/accounting must stay consistent or user quotas leak; watch-queue pipes add special lock ordering and loss-notification behavior.
- Study notes: focus on ring-buffer invariants (`head/tail` unmasked, power-of-two ring), the merge-small-write optimization in `anon_pipe_write()`, wakeup suppression logic (`wake_writer` / `wake_next_writer` / `wake_next_reader`), and how quota enforcement is applied both on initial allocation and dynamic resize.

## `sources/bpf-next/fs/pnode.c`
- Purpose: mount propagation engine for shared/slave/private/unbindable mount trees, including propagation-aware clone/attach and propagated unmount selection.
- Important symbols: `change_mnt_propagation()`, `bulk_make_private()`, `propagate_mnt()`, `propagate_umount()`, `propagate_mount_busy()`, `propagation_would_overmount()`, plus traversal helpers like `propagation_next()`, `next_group()`, and `find_master()`.
- Dependencies: relies on `struct mount` topology (`mnt_master`, peer/share lists, slave lists, `overmount`), namespace membership, mountpoint lookup, and helpers from `mount.c`/`internal.h` such as `copy_tree()`, `count_mounts()`, `__lookup_mnt()`, `move_from_ns()`.
- Integration role: this file is the propagation policy layer used when mount attributes change, mounts are replicated across peer groups, or an unmount must expand to propagated copies.
- Risks: the algorithms mutate linked peer/slave graphs in place; incorrect marking or traversal can leak group IDs, break propagation graphs, or over/under-unmount. Locking assumptions are explicit and critical (`namespace_sem`, `mount_lock`, stable mountpoints).
- Study notes: read `propagate_mnt()` and `propagate_umount()` as graph algorithms. The comments around “non-shifting”, “non-revealing”, and overmount reparenting are key to understanding why candidate trimming is multi-phase.

## `sources/bpf-next/fs/pnode.h`
- Purpose: local interface for mount propagation code, defining mount-state predicates, clone flags, and exported propagation helpers.
- Important symbols/macros: `IS_MNT_SHARED`, `IS_MNT_SLAVE`, `IS_MNT_NEW`, `IS_MNT_UNBINDABLE`, `IS_MNT_MARKED`, `IS_MNT_LOCKED`; clone flags `CL_SLAVE`, `CL_MAKE_SHARED`, `CL_PRIVATE`, etc.; helpers `set_mnt_shared()` and `peers()`.
- Dependencies: depends on `struct mount` and `struct mountpoint` from local mount headers; function declarations bind this header to propagation and mount-copy logic implemented elsewhere.
- Integration role: provides the vocabulary and API boundary between propagation policy (`pnode.c`) and the rest of mount namespace code.
- Risks: these are low-level flag macros over mutable mount state; misuse can bypass invariants because most are raw bit tests/setters with no safety checks.
- Study notes: `peers()` is central: peer-group identity is purely `mnt_group_id != 0` equality. `IS_MNT_NEW(m)` means “not yet attached to a namespace”, which is easy to misread.

## `sources/bpf-next/fs/posix_acl.c`
- Purpose: generic VFS POSIX ACL support: caching, validation, mode/ACL translation, permission checks, xattr conversion, and VFS set/get/remove ACL orchestration.
- Important symbols: cache API (`get_cached_acl()`, `set_cached_acl()`, `forget_*`), fetch path `__get_acl()`, ACL constructors/transforms (`posix_acl_alloc()`, `posix_acl_clone()`, `posix_acl_from_mode()`, `posix_acl_equiv_mode()`), permission path `posix_acl_permission()`, xattr bridges `posix_acl_from_xattr()` / `posix_acl_to_xattr()`, and VFS entrypoints `vfs_set_acl()`, `vfs_get_acl()`, `vfs_remove_acl()`.
- Configuration/semantics: honors `IS_POSIXACL(inode)`, filesystem hooks `get_acl`, `get_inode_acl`, `set_acl`, and idmapped mounts via `struct mnt_idmap`; default/access ACL types are split between `inode->i_acl` and `inode->i_default_acl`.
- Dependencies: ties together inode ops, user namespaces, idmapping helpers (`make_vfsuid`, `from_vfsuid`, etc.), xattr names/types, security hooks, fsnotify, delegation breaking, and i_version/ctime updates for simple in-memory ACL implementations.
- Integration role: this is the generic ACL layer most filesystems call into rather than reimplementing validation, chmod/create masking, or user/kernel xattr representation handling.
- Risks: cache races are intentionally managed via sentinel values and `cmpxchg`; mistakes here would cause stale ACLs or refcount bugs. Idmapped mount translation is another sensitive area: ACLs are cached in filesystem identity, not mount identity, so conversion points matter.
- Study notes: `__get_acl()` is the concurrency-heavy part worth tracing first. Then study the two mode-masking helpers (`posix_acl_create_masq()`, `__posix_acl_chmod_masq()`) because they explain how ACLs and inode mode bits stay consistent.

## `sources/bpf-next/fs/proc/Kconfig`
- Purpose: Kconfig surface for procfs and key `/proc` subfeatures.
- Important symbols: `PROC_FS`, `PROC_KCORE`, `PROC_VMCORE`, `PROC_VMCORE_DEVICE_DUMP`, `PROC_SYSCTL`, `PROC_PAGE_MONITOR`, `PROC_CHILDREN`, `PROC_PID_ARCH_STATUS`, `PROC_CPU_RESCTRL`.
- Dependencies/config wiring: options gate procfs compilation and specific files under `/proc`; several select or depend on subsystem configs like `MMU`, `CRASH_DUMP`, `SYSCTL`, `VIRTIO_MEM`.
- Integration role: determines which procfs source files and runtime interfaces are compiled in; directly controls conditionals seen in the adjacent proc source.
- Risks: disabling options removes user-visible ABI files; enabling crash/core interfaces pulls in sensitive debug/export surfaces.
- Study notes: pair this with `fs/proc/Makefile` and with `#ifdef CONFIG_*` blocks in `base.c`/`array.c` to map Kconfig options to concrete proc entries.

## `sources/bpf-next/fs/proc/Makefile`
- Purpose: build manifest for procfs object composition.
- Important symbols: top-level `obj-y += proc.o`, composite `proc-y`, and conditional inclusions like `proc-$(CONFIG_PROC_SYSCTL) += proc_sysctl.o`, `proc-$(CONFIG_PROC_VMCORE) += vmcore.o`.
- Dependencies: reflects Kconfig-controlled compilation and the MMU split between `task_nommu.o` and `task_mmu.o`; also sets a per-file warning suppression for `task_mmu.o`.
- Integration role: defines the concrete procfs object graph the kernel links, so it is the quickest map from feature toggles to implementation files.
- Risks: build-time only, but missing/incorrect object wiring would silently drop proc entries or feature support.
- Study notes: use this file as the index for procfs subsystem boundaries; `base.o`, `generic.o`, `array.o`, and `fd.o` are the main per-task/proc tree core in this subset.

## `sources/bpf-next/fs/proc/array.c`
- Purpose: seqfile renderers for many `/proc/<pid>` text views, especially `status`, `stat`, `statm`, signal/capability rendering, and optional `children`.
- Important symbols: `proc_task_name()`, `proc_pid_status()`, `do_task_stat()`, `proc_tid_stat()`, `proc_tgid_stat()`, `proc_pid_statm()`, `render_sigset_t()`, `task_sig()`, `task_cap()`, `task_seccomp()`.
- Configuration: conditional output for `CONFIG_PID_NS`, `CONFIG_SECCOMP`, `CONFIG_SECCOMP_FILTER`, `CONFIG_TRANSPARENT_HUGEPAGE`, and optional `CONFIG_PROC_CHILDREN`.
- Dependencies: reads task credentials, signals, cpumasks, seccomp state, mm stats, namespace-relative pids, scheduler counters, and architecture hooks like `arch_prctl_spec_ctrl_get()` and `arch_proc_pid_thread_features()`.
- Integration role: backs the human-readable process inspection files declared in `base.c`; many proc entries are thin wrappers around these formatters.
- Risks: proc ABI stability matters here because userspace parsers depend on field order and formatting, especially `/proc/<pid>/stat`. Access is intentionally racy in places; exposing stable enough snapshots without heavy locking is the design tradeoff.
- Study notes: `/proc/<pid>/stat` formatting in `do_task_stat()` is dense and ABI-sensitive; treat it as append-only/ordering-sensitive output logic. `proc_pid_status()` is easier to read and shows how namespace/idmap rendering works.

## `sources/bpf-next/fs/proc/base.c`
- Purpose: main per-process procfs implementation, covering `/proc/<pid>` and `/proc/<pid>/task/<tid>` inode instantiation, lookup/readdir, permissions, and many concrete file operations (`cmdline`, `mem`, `maps` links, OOM knobs, timerslack, attributes, etc.).
- Important symbols: `struct pid_entry` and its macros (`DIR`, `REG`, `ONE`, `LNK`, `ATTR`), `proc_pid_lookup()`, `proc_pid_readdir()`, `proc_task_lookup()`, `proc_task_readdir()`, `proc_pid_make_inode()`, `proc_fill_cache()`, `proc_mem_open()/mem_rw()`, and the large `tgid_base_stuff[]` / `tid_base_stuff[]` entry tables.
- Configuration: many entries are behind `CONFIG_*` blocks (`SECURITY`, `STACKTRACE`, `SCHED_INFO`, `TIME_NS`, `ELF_CORE`, `USER_NS`, `KSM`, etc.). Early boot param `proc_mem.force_override=` sets `proc_mem_force_override`.
- Dependencies: deep coupling to task lifetime, pid namespaces, ptrace permission checks, task/mm internals, seqfiles, LSM hooks, user namespaces, mount namespace views, and procfs-specific helpers from `internal.h`, `fd.h`, and other proc files.
- Integration role: this is the procfs process tree hub. It wires formatter functions from `array.c`, fd helpers from `fd.c`, namespace/mount/map operations from other proc modules, and exposes the per-task filesystem ABI.
- Risks: very high. Task lifetime, permission checks, and proc ABI stability all intersect here. Notable sensitive areas are `/proc/<pid>/mem`, symlink targets (`cwd`, `root`, `exe`, `map_files`), hidepid behavior, and mutable control files such as OOM knobs or `loginuid`.
- Study notes: start with `struct pid_entry` tables to see the exported filesystem surface, then trace instantiation (`proc_pident_instantiate`, `proc_pid_instantiate`, `proc_task_instantiate`). `proc_mem_*` is the most security-sensitive path in this subset.

## `sources/bpf-next/fs/proc/bootconfig.c`
- Purpose: publishes parsed extra boot configuration as `/proc/bootconfig`.
- Important symbols: `copy_xbc_key_value_list()`, `boot_config_proc_show()`, `proc_boot_config_init()`, static buffer `saved_boot_config`.
- Dependencies: bootconfig parser/tree APIs (`xbc_*`), boot command line globals, proc single-file helpers.
- Integration role: converts bootconfig parse results into a stable proc text dump during init and stores a preformatted snapshot for later reads.
- Risks: init-time formatting logic must size the buffer correctly; quoting logic distinguishes embedded `"` by switching to `'`, which is simple but output-format sensitive.
- Study notes: `copy_xbc_key_value_list(NULL, 0)` is used as a sizing pass, then rerun to fill the allocated buffer. The function appends bootloader parameters only when extra options are present.

## `sources/bpf-next/fs/proc/cmdline.c`
- Purpose: implements `/proc/cmdline`.
- Important symbols: `cmdline_proc_show()`, `proc_cmdline_init()`.
- Dependencies: global `saved_command_line` and `saved_command_line_len`, proc single-file helpers.
- Integration role: simple init-time proc entry exposing the kernel command line; marks the entry permanent and sets `pde->size`.
- Risks: low; output ABI is just the saved command line plus newline.
- Study notes: this file is minimal but shows the common `proc_create_single()` + `pde_make_permanent()` pattern used for stable proc entries.

## `sources/bpf-next/fs/proc/consoles.c`
- Purpose: seqfile implementation of `/proc/consoles`, listing registered kernel consoles with flags and optional tty device numbers.
- Important symbols: `show_console_dev()`, seq ops `c_start/c_next/c_stop`, `proc_consoles_init()`.
- Dependencies: console list traversal, `console_lock()` for `con->device()` serialization, tty driver major/minor mapping.
- Integration role: exposes console registration state to userspace in a compact textual format.
- Risks: locking is the interesting part: traversal uses `console_list_lock()`, but device lookup still takes `console_lock()` because console state can change concurrently.
- Study notes: the output encodes readability/writability/unblank support plus a small flag legend (`E`, `C`, `B`, `N`, etc.); useful example of proc seq iteration over an hlist.

## `sources/bpf-next/fs/proc/cpuinfo.c`
- Purpose: registers `/proc/cpuinfo`.
- Important symbols: `cpuinfo_open()`, `cpuinfo_proc_ops`, `proc_cpuinfo_init()`, external `cpuinfo_op`.
- Dependencies: architecture/platform-supplied `cpuinfo_op` seq operations and generic proc/seq plumbing.
- Integration role: thin wrapper that attaches the CPU-info producer to the procfs namespace.
- Risks: low in this file; the real ABI/content complexity lives in the externally defined `cpuinfo_op`.
- Study notes: uses `struct proc_ops` instead of `struct file_operations`, and marks the entry permanent through `PROC_ENTRY_PERMANENT`.

## `sources/bpf-next/fs/proc/devices.c`
- Purpose: seqfile producer for `/proc/devices`, enumerating registered character and block device major numbers.
- Important symbols: `devinfo_show()`, `devinfo_start()/next()/stop()`, `devinfo_ops`, `proc_devices_init()`.
- Dependencies: `chrdev_show()`, optional `blkdev_show()`, and the compile-time major-number limits `CHRDEV_MAJOR_MAX` and `BLKDEV_MAJOR_MAX`.
- Integration role: exports the device-major registry as a proc text file.
- Risks: low; the interface is read-only and iteration is straightforward.
- Study notes: the iterator walks an integer range, not a dynamic list; it prints section headers when the position crosses from char to block majors.

## `sources/bpf-next/fs/proc/fd.c`
- Purpose: implementation of `/proc/<pid>/fd` and `/proc/<pid>/fdinfo`, including symlink targets, per-fd metadata, lookup/readdir, and permission checks.
- Important symbols: `proc_fd_link()`, `proc_fd_instantiate()`, `proc_fdinfo_instantiate()`, `proc_lookupfd_common()`, `proc_readfd_common()`, `proc_fd_permission()`, `proc_fdinfo_permission()`, `seq_show()` for fdinfo payload.
- Dependencies: per-task file tables, ptrace access checks, file reference helpers (`fget_task`, `fget_task_next`), proc inode helpers (`proc_fd(inode)`), and fd lock reporting via `show_fd_locks()`.
- Integration role: this file provides the dynamic per-fd subtree referenced from `base.c` entry tables; it is one of the most frequently used proc per-task interfaces.
- Risks: lifetime and permission edges are important. Revalidation must cope with closed/reused fds, and fd symlinks are sensitive because they expose real paths. `proc_fd_permission()` intentionally relaxes access for same-thread-group `/proc/self/fd` use after setuid transitions.
- Study notes: compare `/fd` vs `/fdinfo`: same directory scan machinery, different inode instantiation and permission model. `tid_fd_update_inode()` dynamically derives symlink mode bits from the underlying file mode.

## `sources/bpf-next/fs/proc/fd.h`
- Purpose: local declarations for proc fd/fdinfo support.
- Important symbols: externs for `proc_fd_operations`, `proc_fd_inode_operations`, `proc_fdinfo_operations`, `proc_fdinfo_inode_operations`, `proc_fd_permission()`, and inline helper `proc_fd()`.
- Dependencies: `PROC_I(inode)->fd` storage in proc inodes.
- Integration role: small header used by `base.c` and related proc code to hook fd directories into pid entry tables.
- Risks: minimal; the inline accessor assumes the inode is a proc inode with an fd field set.
- Study notes: this header mostly documents the public surface of `fd.c` within procfs.

## `sources/bpf-next/fs/proc/generic.c`
- Purpose: generic procfs tree management for non-task proc entries: `proc_dir_entry` allocation, registration/removal, name translation, lookup/readdir, seq/single wrappers, and inode metadata handling.
- Important symbols: `proc_register()`, `__proc_create()`, `proc_create_data()`, `proc_create_seq_private()`, `proc_create_single_data()`, `proc_lookup_de()`, `proc_readdir_de()`, `remove_proc_entry()`, `remove_proc_subtree()`, `proc_simple_write()`.
- Data structures: proc subdirectories are stored in an rbtree under `proc_subdir_lock`; dynamic inode numbers come from `proc_inum_ida` with a high range starting at `PROC_DYNAMIC_FIRST`.
- Dependencies: `struct proc_dir_entry`, proc root state from `internal.h`, VFS inode/dentry operations, seq_file wrappers, IDA allocator, and proc-specific rundown/refcount helpers like `pde_get/pde_put`.
- Integration role: this is the generic procfs infrastructure that modules and core kernel code use to create/remove `/proc` entries; the simpler proc files in this subset all sit on top of it.
- Risks: registration/removal races are central. The code tracks in-use state and avoids negative dentries for proc lookups; bad lifetime handling here would corrupt the proc namespace or leak entries. Removal of “permanent” entries is explicitly warned against.
- Study notes: start with `proc_register()` and `__proc_create()` to understand object lifetime, then read `proc_lookup_de()` / `proc_readdir_de()` to see how the in-memory proc tree maps to dentries/inodes.
