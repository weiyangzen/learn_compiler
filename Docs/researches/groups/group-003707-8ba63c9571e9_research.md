## `sources/bpf-next/fs/xfs/xfs_stats.c`
- Purpose: aggregates and exposes XFS runtime statistics from per-CPU `struct xfsstats` storage, and provides reset logic plus legacy `/proc` compatibility.
- Important symbols: `counter_val()` sums a 32-bit counter at an index across `for_each_possible_cpu`; `xfs_stats_format()` emits grouped text stats plus 64-bit “extra precision” counters (`xs_xstrat_bytes`, `xs_write_bytes`, `xs_read_bytes`, `xs_defer_relog`, `xs_gc_bytes`); `xfs_stats_clearall()` zeroes per-CPU stats but preserves stateful inode counters `xs_inodes_active` and `xs_inodes_meta`.
- Dependencies: relies on the layout contract from `xfs_stats.h` via `xfsstats_offset(...)`, Linux per-CPU APIs, `scnprintf`, `seq_file`, procfs helpers, and the global `xfsstats`.
- Integration role: backs sysfs stats output (`xfs_sysfs.c`), global/module-level counters initialized in `xfs_super.c`, and optional procfs nodes `fs/xfs/stat`, `fs/xfs/xqmstat`, `fs/xfs/xqm`.
- Risks: formatting depends on `struct __xfsstats` field order matching the `xstats[]` endpoint table; reordering fields without updating endpoints changes exported ABI/text layout. `PATH_MAX` is used as the formatting bound, so output shape is constrained by that fixed buffer contract.
- Study notes: the grouped loop uses a monotonic `j` cursor, so each section boundary is encoded only by offsets, not explicit field lists; quota proc output is maintained as legacy compatibility rather than the main reporting path.

## `sources/bpf-next/fs/xfs/xfs_stats.h`
- Purpose: defines the on-CPU XFS statistics layout, btree-stat index conventions, and fast macros for updating both global and per-mount counters.
- Important symbols: `enum` `__XBTS_*` defines fixed per-btree counter offsets; `struct __xfsstats` is the canonical stats layout; `xfsstats_offset(f)` and `XFS_STATS_CALC_INDEX(member)` convert struct offsets to 32-bit index space; `struct xfsstats` overlays struct and array access.
- Dependencies: uses `linux/percpu.h`; assumes an external `struct xstats xfsstats` and per-mount `mp->m_stats.xs_stats` fields exist elsewhere.
- Integration role: this header is the ABI contract for all stats producers and for text/sysfs/proc formatting code. The `XFS_STATS_*` macros are the write-side API used throughout XFS.
- Risks: the array view is only sized through `xfsstats_offset(xs_qm_dquot)`, so later 64-bit fields are intentionally excluded from generic 32-bit indexed updates. Any struct layout change can silently break index-based consumers. `XFS_STATS_DEC_OFF` appears to be a no-op macro body instead of decrementing, which is a strong review point.
- Study notes: the layout intentionally appends new btree stat families in emission order to preserve stable offsets; the split between 32-bit indexed counters and trailing 64-bit precision counters is central to understanding formatting code.

## `sources/bpf-next/fs/xfs/xfs_super.c`
- Purpose: primary XFS filesystem registration, mount/remount/unmount orchestration, mount-option parsing, device setup, workqueue/cache initialization, superblock ops, and module init/exit.
- Important symbols/configuration:
  - Mount parsing: `xfs_fs_parameters[]`, `xfs_fs_parse_param()`, `xfs_fs_validate_params()`, `xfs_finish_flags()`, `xfs_mount_set_dax_mode()`, `dax_param_enums`.
  - Mount lifecycle: `xfs_fs_fill_super()`, `xfs_fs_get_tree()`, `xfs_fs_reconfigure()`, `xfs_fs_put_super()`, `xfs_kill_sb()`.
  - Device/workqueue/counter setup: `xfs_open_devices()`, `xfs_setup_devices()`, `xfs_init_mount_workqueues()`, `xfs_init_percpu_counters()`, `xfs_inodegc_init_percpu()`.
  - Super ops: `xfs_super_operations` wires sync, freeze/unfreeze, statfs, show_options, shrinker hooks, shutdown, stats, and fs error reporting.
  - Module init/exit: `init_xfs_fs()` / `exit_xfs_fs()` initialize caches, workqueues, procfs, sysctl, sysfs, quota, and register the filesystem type.
- Dependencies: extensive reliance on XFS subsystems (`log`, `quota`, `reflink`, `inodegc`, blockgc, zoned RT, scrub stats, healthmon, sysfs/procfs/sysctl`) and VFS/kernel facilities (`fs_context`, `super_operations`, workqueues, kmem caches, percpu counters, block device APIs).
- Integration role: this is the top-level coordinator tying together global module state (`xfs_debugfs`, `xfs_kset`, global `xfsstats`), per-mount state (`struct xfs_mount`), and VFS-visible behaviors.
- Risks:
  - `suffix_kstrtoint()` and `suffix_kstrtoull()` assign `*res = _res << shift_left_factor` even when parsing fails, so callers may receive garbage on error paths.
  - Parsers assume non-empty strings before `last = strlen(value) - 1`; empty input would index before buffer start.
  - Mount/remount correctness depends on many staged cleanup labels; resource ordering is deliberate and fragile.
  - Feature gating is strict and scattered: DAX, reflink, zoned RT, V4 format, ASCII CI, quota combinations, and blocksize/page-cache limits all have separate policy checks.
- Study notes:
  - `xfs_fs_fill_super()` is the best entry point for mount flow study: parse/validate, open devices, init runtime structures, read superblocks, apply feature policy, mount fs, build root.
  - `xfs_remount_ro()` and `xfs_remount_rw()` show how background workers, reserve pools, and readonly transitions are coordinated.
  - `xfs_set_inode_alloc()` encodes inode32/inode64 allocation policy through per-AG flags rather than a single global toggle.

## `sources/bpf-next/fs/xfs/xfs_super.h`
- Purpose: lightweight public interface for superblock-level XFS support, feature-string composition, and a few exported helpers/macros.
- Important symbols: `XFS_VERSION_STRING`, `XFS_BUILD_OPTIONS`, `XFS_WQFLAGS`, `XFS_M(sb)`, `set_posix_acl_flag(sb)`, quota init/exit stubs, and prototypes for `xfs_flush_inodes`, `xfs_set_inode_alloc`, `xfs_reinit_percpu_counters`, `xfs_debugfs_mkdir`.
- Dependencies: build-time behavior is driven by `CONFIG_XFS_QUOTA`, `CONFIG_XFS_POSIX_ACL`, `CONFIG_XFS_RT`, `CONFIG_XFS_ONLINE_SCRUB`, `CONFIG_XFS_ONLINE_REPAIR`, `CONFIG_XFS_WARN`, `CONFIG_XFS_ASSERT_FATAL`, and `DEBUG`.
- Integration role: used by mount/init code to expose build capabilities in logs and to abstract config-dependent helpers without littering call sites with ifdefs.
- Risks: `XFS_BUILD_OPTIONS` is part of user-visible module description/version output, so changing macro ordering/content alters externally visible strings.
- Study notes: `XFS_WQFLAGS` adds `WQ_SYSFS` only under `DEBUG`, which explains why some workqueue visibility differs by build.

## `sources/bpf-next/fs/xfs/xfs_symlink.c`
- Purpose: implements symlink read, create, and inactive-time cleanup for XFS, including both inline and remote symlink storage.
- Important symbols:
  - `xfs_readlink()` validates inode state and symlink length, then reads either local fork data or remote blocks via `xfs_symlink_remote_read()`.
  - `xfs_symlink()` performs quota allocation, optional parent-pointer setup, transaction allocation, inode creation, target write, and directory entry insertion.
  - `xfs_inactive_symlink()` / `xfs_inactive_symlink_rmt()` reclaim remote symlink blocks during inode inactivation.
- Dependencies: heavy use of XFS transaction, inode, quota, directory, parent-pointer, remote-symlink, and health APIs; interacts with VFS via `i_size_write` and inode mode updates.
- Integration role: this is the symlink implementation behind VFS operations, and it participates in journaling, quota charging, parent-pointer updates, and corruption reporting.
- Risks:
  - Cleanup is transaction-sensitive: comments explicitly avoid recursive transactions and deadlocks during error unwinding.
  - Remote symlink reclaim rewrites inode type to regular file after zeroing size; that is intentional corruption-avoidance behavior and surprising if read out of context.
  - `dp` lock release is partly delegated to transaction cancel paths, so future edits must preserve lock ownership assumptions.
- Study notes:
  - Inline-vs-remote split is determined by `pathlen <= XFS_LITINO(mp)` and parent-pointer feature state.
  - Corruption handling marks the inode sick with `XFS_SICK_INO_SYMLINK` and returns `-EFSCORRUPTED`; that pattern is worth comparing with other XFS object verifiers.

## `sources/bpf-next/fs/xfs/xfs_symlink.h`
- Purpose: exports the kernel-internal symlink API for create/read/inactive cleanup.
- Important symbols: `xfs_symlink`, `xfs_readlink`, `xfs_inactive_symlink`.
- Dependencies: depends on `struct mnt_idmap`, `struct xfs_inode`, and `struct xfs_name` definitions from other XFS/VFS headers.
- Integration role: minimal declaration header consumed by other XFS codepaths that invoke symlink operations.
- Risks: none visible beyond normal API coupling; behavior details live entirely in the `.c` file.
- Study notes: useful mainly as an interface map, not as a source of policy or layout information.

## `sources/bpf-next/fs/xfs/xfs_sysctl.c`
- Purpose: registers `/proc/sys/fs/xfs/*` tunables and handlers for runtime configuration of selected XFS globals and stats clearing.
- Important symbols: `xfs_table[]` defines sysctl entries; `xfs_sysctl_register()` / `xfs_sysctl_unregister()` manage registration; proc handlers `xfs_stats_clear_proc_handler()` and `xfs_panic_mask_proc_handler()` add side effects after generic int parsing.
- Dependencies: uses `xfs_params`, global stats (`xfsstats`), `xfs_stats_clearall()`, `xfs_panic_mask`, and Linux sysctl/proc helpers.
- Integration role: complements sysfs with older sysctl-based knobs, especially for error reporting, inheritance defaults, timers, and legacy stats reset.
- Risks:
  - `xfs_deprecated_dointvec_minmax()` exists but is unused in the visible table, suggesting incomplete deprecation wiring or dead code.
  - `xfs_stats_clear_proc_handler()` resets both live stats and `xfs_stats_clear` state; that side effect is easy to miss if only looking at `xfs_params`.
- Study notes: `CONFIG_PROC_FS` gates the custom handlers and the `stats_clear` entry, while `register_sysctl("fs/xfs", ...)` fixes the namespace path.

## `sources/bpf-next/fs/xfs/xfs_sysctl.h`
- Purpose: defines sysctl value containers, the `xfs_params` tunable set, legacy numeric enum identifiers, and the `xfs_globals` debug/runtime globals structure.
- Important symbols: `xfs_sysctl_val_t`, `xfs_param_t`, `struct xfs_globals`, and the config-guarded `xfs_sysctl_register()`/`xfs_sysctl_unregister()` declarations or stubs.
- Dependencies: tied to Linux sysctl support and to many fields consumed elsewhere such as `mount_delay`, `always_cow`, `bload_*_slack`, and timer knobs.
- Integration role: central declaration point for runtime knobs touched from sysctl handlers and sysfs debug attributes.
- Risks: the enum contains historical IDs and commented-out gaps; it reads like legacy compatibility scaffolding rather than a strongly maintained API surface.
- Study notes: `xfs_globals` mixes debug-only fields and always-built fields, so build configuration changes the structure layout and available knobs.

## `sources/bpf-next/fs/xfs/xfs_sysfs.c`
- Purpose: builds XFS sysfs objects and attributes for global debug knobs, statistics, log state, per-mount error handling policy, and zoned filesystem controls.
- Important symbols/configuration:
  - Generic plumbing: `struct xfs_sysfs_attr`, `xfs_sysfs_object_show/store`, `xfs_sysfs_ops`.
  - Debug attrs under `DEBUG`: `bug_on_assert`, `log_recovery_delay`, `mount_delay`, `always_cow`, `pwork_threads`, `larp`, `bload_leaf_slack`, `bload_node_slack`.
  - Stats attrs: `stats_show()` delegates to `xfs_stats_format()`, `stats_clear_store()` calls `xfs_stats_clearall()`.
  - Log attrs: `log_head_lsn`, `log_tail_lsn`, `reserve_grant_head_bytes`, `write_grant_head_bytes`.
  - Error policy attrs: `max_retries`, `retry_timeout_seconds`, `fail_at_unmount`; initialization via `xfs_error_sysfs_init_class()` and `xfs_error_meta_init[]`.
  - Zoned attrs: `max_open_zones`, `nr_open_zones`, `zonegc_low_space`.
- Dependencies: relies on `xfs_sysfs.h` helpers, `xfsstats`, `struct xlog`, `struct xfs_mount`, zone-management code, and XFS error configuration enums/constants.
- Integration role: this is the user-facing sysfs control/reporting layer used by global module setup (`xfs_super.c`) and per-mount setup/teardown (`xfs_mount_sysfs_init/del`).
- Risks:
  - Sysfs hierarchy teardown must mirror setup exactly; `xfs_mount_sysfs_del()` manually walks nested error cfg objects.
  - Some show helpers use `snprintf` while others use `sysfs_emit`; style is mixed, though behavior is still conventional.
  - `max_open_zones_show()` subtracts `XFS_OPEN_GC_ZONES`, so visible capacity intentionally differs from internal accounting.
- Study notes:
  - The error-policy tree is structured as `.../error/metadata/<errno>/...`; `xfs_error_get_cfg()` maps runtime errno values back into this sysfs-configured policy table.
  - `xfs_mp_ktype` currently has no mount-root attributes of its own; it mainly serves as a directory anchor.

## `sources/bpf-next/fs/xfs/xfs_sysfs.h`
- Purpose: small helper layer for XFS kobject lifecycle and per-mount sysfs init/teardown declarations.
- Important symbols: `to_kobj()`, `xfs_sysfs_release()`, `xfs_sysfs_init()`, `xfs_sysfs_del()`, plus exported `xfs_dbg_ktype`, `xfs_log_ktype`, `xfs_stats_ktype`.
- Dependencies: depends on an `xfs_kobj` wrapper with a `completion`, and on generic kobject APIs.
- Integration role: provides the common object management pattern used throughout `xfs_sysfs.c`, especially the completion-based wait in `xfs_sysfs_del()`.
- Risks: callers must only call `xfs_sysfs_del()` on initialized objects; teardown waits for release completion, so mismatched init/del sequencing can block or misbehave.
- Study notes: the completion-based release handshake is the key reason sysfs teardown code in XFS is explicit instead of fire-and-forget.

## `sources/bpf-next/fs/xfs/xfs_trace.c`
- Purpose: translation unit that instantiates XFS tracepoints by pulling in the full header dependency set and defining `CREATE_TRACE_POINTS` before including `xfs_trace.h`.
- Important symbols: `#define CREATE_TRACE_POINTS` is the operative line; everything else is dependency setup for trace event implementations and type visibility.
- Dependencies: includes a broad cross-section of XFS headers plus `linux/iomap.h` and `linux/fserror.h`, indicating tracepoints touch many subsystems.
- Integration role: central tracepoint definition file; other files can include trace headers without re-instantiating tracepoint storage.
- Risks: include-order sensitivity is explicit in the comment; helpers must be available before `xfs_trace.h` is included, so refactoring imports here can break trace generation.
- Study notes: this file is mostly build/linkage infrastructure rather than runtime logic, but it is ABI-relevant for kernel tracing instrumentation.
