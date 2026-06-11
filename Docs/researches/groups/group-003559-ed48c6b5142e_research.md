## `sources/bpf-next/fs/dcache.c`
- Purpose: core VFS dentry cache implementation: name storage/comparison, dentry allocation/freeing, alias management, lookup, rename/move, LRU/shrinker behavior, unmount pruning, and cache/sysctl initialization.
- Important symbols/configuration: `rename_lock` seqlock serializes rename-sensitive traversal; `dentry_hashtable`/`d_hash_shift` back the main lookup table; per-CPU counters `nr_dentry`, `nr_dentry_unused`, `nr_dentry_negative`; sysctls `vfs_cache_pressure`, `vfs_cache_pressure_denom`, `dentry-negative`; `external_name` handles long names with RCU-delayed freeing; `DCACHE_*` flags drive lifecycle and type state.
- Dependencies: deep coupling to VFS inode/superblock state, fsnotify, fscrypt, security hooks, RCU, seqcount/lockref, list_lru, sysctl/proc, runtime constants, slab caches, and mount code via `internal.h`/`mount.h`.
- Integration role: this is the shared dcache engine used by all filesystems. Filesystems plug in via `dentry_operations`, inode ops, aliasing (`d_splice_alias`, `d_obtain_alias`), and mount/unmount flows. Memory reclaim enters via `prune_dcache_sb()` and `shrink_dcache_*()`.
- Risks: extremely lock-order-sensitive (`i_lock`/`d_lock`/LRU/hash/root locks); many RCU + seqcount fast paths can fail subtly under rename races; negative dentry accounting depends on exact list-state flags; parallel lookup (`d_alloc_parallel`) and in-lookup hashing are easy to misuse; rename/move paths mutate parent/name/hash state under nested locking.
- Study notes: track lifecycle through `__d_alloc` → `d_add`/`d_instantiate` → `d_lookup`/`dput` → `__dentry_kill`; compare lockless lookup `__d_lookup_rcu()` with refcounted `__d_lookup()`; understand shrink flow `d_lru_*`, `select_collect*`, `shrink_dentry_list`; note how name snapshots/refcounted external names avoid rename/use-after-free races.

## `sources/bpf-next/fs/debugfs/Makefile`
- Purpose: build wiring for the `debugfs` filesystem.
- Important symbols/configuration: `debugfs-objs := inode.o file.o`; top-level object enabled by `CONFIG_DEBUG_FS`.
- Dependencies: Kbuild `obj-$(CONFIG_DEBUG_FS)` conditional.
- Integration role: packages the inode/mount implementation and file helper layer into `debugfs.o`.
- Risks: none beyond config gating; if `CONFIG_DEBUG_FS` is off, all runtime helpers must tolerate `-ENODEV`/non-initialization.
- Study notes: this split matches control-plane code in `inode.c` and file/proxy helpers in `file.c`.

## `sources/bpf-next/fs/debugfs/file.c`
- Purpose: debugfs file-access layer: removal-safe open/read/write/ioctl/poll proxies, cancellation handling, lockdown enforcement, and convenience creators for typed scalar/string/blob/register files.
- Important symbols/configuration: `debugfs_fsdata` is lazily installed in `dentry->d_fsdata` by `__debugfs_file_get()`; proxy fops `debugfs_open_proxy_file_operations`, `debugfs_full_proxy_file_operations`, `debugfs_full_short_proxy_file_operations`; macros `FULL_PROXY_FUNC`/`SHORT_PROXY_FUNC`; lockdown filter `debugfs_locked_down()`.
- Dependencies: relies on `DEBUGFS_I(inode)` from `internal.h`, dcache removal state (`d_unlinked`), refcount/completion/mutex primitives, `simple_attr_*`, seq_file, PM runtime, I/O memory helpers, security lockdown hooks.
- Integration role: all regular debugfs file creation paths in `inode.c` route here through proxy fops so module/file operations remain safe while dentries are being removed. Also exposes many exported helper constructors (`debugfs_create_u32`, `debugfs_create_bool`, `debugfs_create_regset32`, etc.).
- Risks: file implementations passed to `_unsafe` creators must call `debugfs_file_get()`/`put()` correctly; cancellation API requires balanced `debugfs_enter_cancellation()`/`leave_cancellation()`; string writes use RCU replacement and `synchronize_rcu()`, so callers must treat stored pointers as dynamically replaced; lockdown behavior depends on mode bits and operation surface.
- Study notes: read `__debugfs_file_get()` together with removal path in `inode.c`; understand difference between “open proxy only” vs “full proxy” protection; typed creators are thin wrappers over `DEFINE_DEBUGFS_ATTRIBUTE` or small bespoke fops.

## `sources/bpf-next/fs/debugfs/inode.c`
- Purpose: debugfs filesystem/mount implementation plus creation/removal/rename APIs for files, directories, symlinks, and automount points.
- Important symbols/configuration: mount-global state `debugfs_mount`, `debugfs_mount_count`, `debugfs_registered`, `debugfs_enabled`; mount options via `debugfs_fs_info` and `debugfs_param_specs` (`uid`, `gid`, `mode`, `source`); dentry ops `debugfs_dops`; inode cache `debugfs_inode_cachep`.
- Dependencies: fs_context API, simplefs helpers (`simple_fill_super`, `simple_start_creating`, `simple_recursive_removal`), fsnotify, sysfs mount point registration, security lockdown checks in `debugfs_setattr`, and file-layer proxies from `file.c`.
- Integration role: this is the filesystem registration point (`register_filesystem` in `debugfs_init`) and the creator/remover API used by other kernel subsystems. It binds created dentries to persistent inodes with proxy fops and removal-safe `d_fsdata`.
- Risks: removal is synchronous with active users through `__debugfs_file_removed()`, so buggy file handlers can stall remove paths; `debugfs_create_file_unsafe()` intentionally shifts lifetime responsibility to callers; remount logic copies full option state, so semantics depend on defaults rather than “only changed fields”.
- Study notes: follow creation flow `debugfs_start_creating()` → `__debugfs_create_file()`/dir/symlink helpers → `d_make_persistent()`; pair with `file.c` for removal safety; `debugfs_change_name()` is a thin VFS rename wrapper using name snapshots and fsnotify.

## `sources/bpf-next/fs/debugfs/internal.h`
- Purpose: internal debugfs shared declarations for inode-private metadata, proxy fops, and per-dentry file-state.
- Important symbols/configuration: `struct debugfs_inode_info` stores union of raw backend handler pointers (`real_fops`, `short_fops`, `automount`) plus `aux`; `DEBUGFS_I()` accessor; `struct debugfs_fsdata` tracks `active_users`, drained completion, cancellations list/mutex, and method bitmask (`HAS_READ`, `HAS_WRITE`, `HAS_LSEEK`, `HAS_POLL`, `HAS_IOCTL`).
- Dependencies: Linux inode, list, mutex, completion, refcount types; consumed by both `inode.c` and `file.c`.
- Integration role: the ABI between debugfs inode creation and runtime proxying/removal logic.
- Risks: `raw` union member must be interpreted consistently with creation path; `debugfs_fsdata` lifetime is tied to dentry release and concurrent file operations.
- Study notes: use this header as the map for how `inode.c` seeds per-inode metadata and how `file.c` resolves backend operations.

## `sources/bpf-next/fs/devpts/Makefile`
- Purpose: Kbuild entry for the `devpts` filesystem.
- Important symbols/configuration: `obj-$(CONFIG_UNIX98_PTYS) += devpts.o`, with `devpts-$(CONFIG_UNIX98_PTYS) := inode.o`.
- Dependencies: `CONFIG_UNIX98_PTYS`.
- Integration role: compiles the single-source devpts implementation when Unix98 PTYs are enabled.
- Risks: none in the build logic itself.
- Study notes: all visible functionality lives in `inode.c`.

## `sources/bpf-next/fs/devpts/inode.c`
- Purpose: devpts filesystem implementation for PTY slave nodes and the per-mount `ptmx` node, including mount options, mount discovery, and PTY index allocation.
- Important symbols/configuration: global PTY limits via sysctl table (`max`, `reserve`, `nr`); mount options in `struct pts_mount_opts` (`uid`, `gid`, `mode`, `ptmxmode`, `newinstance`, `max`); per-superblock `struct pts_fs_info` with `allocated_ptys`, `sb`, `ptmx_inode`; filesystem type `devpts_fs_type`.
- Dependencies: fs_context and mount helpers, ida allocator, TTY/device number constants, dcache helpers (`d_make_root`, `d_make_persistent`, `d_make_discardable`), fsnotify, sysctl.
- Integration role: provides the namespace-aware `/dev/pts` backing store used by PTY code. External PTY code calls `devpts_new_index()`, `devpts_pty_new()`, `devpts_get_priv()`, `devpts_pty_kill()`, `devpts_acquire()/release()`, and `devpts_mntget()`.
- Risks: PTY accounting is global (`pty_count`) but IDs are per-instance (`ida`); remount intentionally updates most options wholesale except reserve; `devpts_mntget()` path resolution around bind mounts is subtle; `ptmx` inode is stored as borrowed state and updated on remount.
- Study notes: separate filesystem setup (`devpts_fill_super`, `mknod_ptmx`) from runtime PTY lifecycle (`devpts_new_index`, `devpts_pty_new`, `devpts_pty_kill`); note that created slave dentries are made persistent then immediately `dput()`’d.

## `sources/bpf-next/fs/direct-io.c`
- Purpose: generic block-device backed O_DIRECT engine for filesystems using `get_block_t`, handling block mapping, page extraction/pinning, BIO assembly/submission, completion, and optional async completion deferral.
- Important symbols/configuration: `struct dio_submit` tracks submission-side mapping/BIO assembly state; `struct dio` tracks shared completion state; `DIO_PAGES` batch size for `iov_iter_extract_pages`; flags `DIO_COMPLETE_ASYNC`/`DIO_COMPLETE_INVALIDATE`; exported entrypoint `__blockdev_direct_IO()`.
- Dependencies: block layer (`bio`, `submit_bio`, blk plugs), inode direct-I/O accounting (`inode_dio_begin/end`), `iov_iter_extract_pages`, buffer_heads and filesystem `get_block`, writeback invalidation helpers, workqueues for deferred completion.
- Integration role: common helper used by filesystems that want old-style `get_block`-based direct I/O instead of iomap. It bridges VFS kiocb/iov_iter semantics to BIOs and completion callbacks (`dio_iodone_t`).
- Risks: alignment handling via `blkfactor` and sub-block zeroing is complex; hole handling returns `-ENOTBLK` on writes to force buffered fallback; async completion/refcounting is delicate; page pinning/unpinning paths differ for pinned vs non-pinned extraction; `end_io` callback ordering matters for extent conversion before cache invalidation.
- Study notes: read top-down from `__blockdev_direct_IO()` into `do_direct_IO()`; understand three phases: page extraction, block mapping, BIO submission; then trace completion via `dio_bio_end_*`, `dio_await_completion()`, `dio_complete()`.

## `sources/bpf-next/fs/dlm/Kconfig`
- Purpose: config surface for the Distributed Lock Manager subsystem and optional debugging.
- Important symbols/configuration: `config DLM` depends on `INET`, `SYSFS`, `CONFIGFS_FS`; `config DLM_DEBUG` depends on `DLM` and exposes lockspace state through debugfs.
- Dependencies: networking plus sysfs/configfs infrastructure are mandatory.
- Integration role: gates compilation of the DLM core and optional `debug_fs.o`.
- Risks: debug mode adds potentially sensitive runtime lock state visibility under debugfs.
- Study notes: use alongside the DLM Makefile to see which objects are conditionally included.

## `sources/bpf-next/fs/dlm/Makefile`
- Purpose: Kbuild manifest for DLM core object aggregation.
- Important symbols/configuration: always-built object list under `dlm-y`; `debug_fs.o` added only with `CONFIG_DLM_DEBUG`.
- Dependencies: `CONFIG_DLM`, optional `CONFIG_DLM_DEBUG`.
- Integration role: shows subsystem composition: callbacks, configuration, communications, recovery, user API, etc.
- Risks: none in build logic; useful for scoping code ownership.
- Study notes: this subset only exposes `ast.*` and `config.*`, but the Makefile shows those are small pieces of a much larger module.

## `sources/bpf-next/fs/dlm/ast.c`
- Purpose: DLM callback delivery machinery for AST/BAST notifications, including suppression of redundant callbacks and optional delayed/workqueue delivery.
- Important symbols/configuration: `dlm_run_callback()`, `dlm_may_skip_callback()`, `dlm_add_cb()`, and callback workqueue lifecycle `dlm_callback_start/stop/suspend/resume`; flags `DLM_CB_BAST`, `DLM_CB_CAST`; lockspace flags `LSFL_CB_DELAY`, `LSFL_SOFTIRQ`, `LSFL_FS`.
- Dependencies: DLM internal types (`dlm_lkb`, `dlm_rsb`, `dlm_ls`, `dlm_callback`), tracepoints, `lvb_table` compatibility matrix, memory alloc/free helpers, user-mode AST path via `dlm_user_add_ast()`, kernel workqueues/list locking.
- Integration role: centralizes how lock state changes are turned into user/kernel callbacks, either immediately, via softirq-style direct invoke, or queued onto an ordered workqueue.
- Risks: skipping logic depends on historical callback modes/timestamps and can suppress duplicates incorrectly if state tracking is wrong; callback context varies by lockspace flags, so callers must tolerate direct invocation or queued execution; suspend/resume batches delayed callbacks with bounded queue draining (`MAX_CB_QUEUE`).
- Study notes: separate “should we emit?” (`dlm_may_skip_callback`) from “how do we deliver?” (`dlm_add_cb`); compare CAST vs BAST handling and note LVB copy hint logic for user locks.

## `sources/bpf-next/fs/dlm/ast.h`
- Purpose: header for DLM callback/AST APIs.
- Important symbols/configuration: declarations for skip analysis, callback allocation helper, enqueueing, and callback workqueue lifecycle.
- Dependencies: DLM internal structs defined elsewhere.
- Integration role: public internal contract between lock-management code and callback subsystem.
- Risks: minimal; correctness depends on callers supplying valid `dlm_lkb`/`dlm_ls` state.
- Study notes: use as the narrow API summary for `ast.c`.

## `sources/bpf-next/fs/dlm/config.c`
- Purpose: configfs-backed runtime configuration for DLM clusters, lockspaces, nodes, and communication endpoints, plus exported query helpers for the core DLM code.
- Important symbols/configuration: configfs hierarchy root `clusters_root` (`/config/dlm/...`); object types `dlm_cluster`, `dlm_space`, `dlm_comm`, `dlm_node`; global config `dlm_config`; defaults such as `DEFAULT_TCP_PORT`, `DEFAULT_PROTOCOL`; configfs attrs for cluster/network tuning, per-comm addresses/marks, and per-node weight/recovery flags.
- Dependencies: configfs subsystem, networking address families, DLM comm layers (`midcomms`, `lowcomms`), rhashtable params for RSB names, capability checks (`CAP_SYS_ADMIN`), and internal list/mutex state.
- Integration role: user space populates cluster topology and transport parameters here; DLM core consumes it through `dlm_config_nodes()`, `dlm_comm_seq()`, `dlm_our_nodeid()`, and `dlm_our_addr()`.
- Risks: global pointers `space_list`, `comm_list`, `local_comm` imply singleton-ish assumptions; address writes require binary `sockaddr_storage` payloads, not text; node removal is deferred into `members_gone` until queried; several settings are mutable only when lowcomms is not running.
- Study notes: distinguish configfs object lifecycle (`make_*`, `drop_*`, `release_*`) from query helpers; `dlm_config_nodes()` materializes a snapshot and clears deferred “gone” entries; comm `seq` values are used as change detection tokens.

## `sources/bpf-next/fs/dlm/config.h`
- Purpose: shared DLM configuration definitions and exported query APIs.
- Important symbols/configuration: `DLM_MAX_SOCKET_BUFSIZE`, `DLM_MAX_ADDR_COUNT`, protocol constants `DLM_PROTO_TCP`/`DLM_PROTO_SCTP`, `struct dlm_config_node`, `struct dlm_config_info`, and `dlm_rhash_rsb_params`.
- Dependencies: DLM constant sizes/types such as `DLM_LOCKSPACE_LEN`, socket address storage, rhashtable.
- Integration role: header consumed by DLM core/transport code to read config snapshots and global transport defaults.
- Risks: config structs are part of internal cross-module ABI, so field semantics must stay consistent with configfs population in `config.c`.
- Study notes: pair with `config.c` to map each configfs attribute to a concrete field and exported helper.
