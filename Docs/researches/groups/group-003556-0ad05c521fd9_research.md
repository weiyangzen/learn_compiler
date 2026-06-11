## `sources/bpf-next/fs/ceph/snap.c`
Purpose: CephFS client-side snapshot realm management, snap-context construction, capsnap queuing/flushing, and snapid-to-anon-bdev caching. This is the core glue between MDS snapshot notifications and writeback correctness.
Key symbols: `ceph_snap_realm` lifecycle (`ceph_get/put/create/lookup/_destroy_snap_realm`), realm topology update (`adjust_snap_realm_parent`, `ceph_update_snap_trace`, `ceph_handle_snap`), context rebuild (`build_snap_context`, `rebuild_snap_realms`), inode snapshot capture (`ceph_queue_cap_snap`, `__ceph_finish_cap_snap`), and `ceph_snapid_map` LRU management. Locking is central: `snap_rwsem`, `snap_empty_lock`, per-realm `inodes_with_caps_lock`, per-inode `i_ceph_lock`, and `snap_flush_lock`.
Dependencies/integration: uses MDS message decoding, cap state from `super.h`/`mds_client.h`, snap-context helpers, writeback queueing, and monitor blocklisting on corrupt traces. It feeds `ceph_flush_snaps()` and inode cap-snap state used by later metadata flush paths.
Risks/study notes: heavy mixed locking/refcount logic, deferred destruction via empty lists, rebuild deferral when parent context is missing, and fail-safe fencing/blocklisting on corrupt trace decode. Study the split between realm topology updates and later dirty-realm cap-snap queueing, plus the special global snap realm refcount rule.

## `sources/bpf-next/fs/ceph/strings.c`
Purpose: stringification helpers for CephFS protocol/state enums used in logs/debugging.
Key symbols: `ceph_mds_state_name`, `ceph_session_op_name`, `ceph_mds_op_name`, `ceph_cap_op_name`, `ceph_lease_op_name`, `ceph_snap_op_name`; all return `"???"` for unknown values.
Dependencies/integration: depends only on Ceph protocol constants from `<linux/ceph/types.h>` and is consumed by logging sites elsewhere (`snap.c` uses `ceph_snap_op_name`).
Risks/study notes: purely diagnostic, but string mismatches can confuse tracing; note the apparent `"setlayou"` typo in `CEPH_MDS_OP_SETLAYOUT`.

## `sources/bpf-next/fs/ceph/subvolume_metrics.c`
Purpose: per-subvolume I/O metrics collection with in-memory RB-tree aggregation, snapshot export, and debugfs dumping.
Key symbols: private `ceph_subvol_metric_rb_entry`, tracker init/enable/clear/destroy, record path (`ceph_subvolume_metrics_record`, `ceph_subvolume_metrics_record_io`), snapshot extraction (`ceph_subvolume_metrics_snapshot`), dump path, and slab cache init/destroy. Concurrency is a single tracker spinlock plus `READ_ONCE`/atomic64 counters.
Dependencies/integration: tied to `ceph_mds_client` and `ceph_inode_info.i_subvolume_id`; uses `ktime` latency measurement, `seq_file` for debugfs, and cache setup from `super.c`.
Risks/study notes: recording is allocation-on-miss with retry to keep lock hold short; snapshotting does a count pass then copy/delete pass, so races are tolerated with a warning if entry count changes. `consume=true` both zeroes and erases entries, so snapshots are destructive by design.

## `sources/bpf-next/fs/ceph/subvolume_metrics.h`
Purpose: public interface and data model for Ceph subvolume I/O metrics.
Key symbols: `ceph_subvol_metric_snapshot`, `ceph_subvolume_metrics_tracker`, enable/record/snapshot/dump APIs, `ceph_subvolume_metrics_record_io`, and inline `ceph_subvolume_metrics_enabled`.
Dependencies/integration: requires `rb_root_cached`, `spinlock_t`, `ktime_t`, `atomic64_t`, and forward declarations for Ceph MDS/inode types; included by `super.c` and metric producers.
Risks/study notes: comments define semantics clearly, especially cumulative debug counters versus per-snapshot data. `enabled` is intentionally lockless-readable, so callers must not assume stronger synchronization than `READ_ONCE`.

## `sources/bpf-next/fs/ceph/super.c`
Purpose: CephFS superblock, mount, remount, unmount, mount-option parsing, fs-client creation/destruction, cache initialization, and module entrypoints.
Key symbols: super ops (`ceph_put_super`, `ceph_statfs`, `ceph_sync_fs`, `ceph_umount_begin`), fs-context parsing (`ceph_parse_mount_param`, `ceph_parse_source`, `ceph_get_tree`, `ceph_reconfigure_fc`), fs-client lifetime (`create_fs_client`, `destroy_fs_client`), cache setup (`init_caches`, `destroy_caches`), stopping blockers, and module params (`disable_send_metrics`, `enable_unsafe_idmap`, read-only mount syntax params).
Dependencies/integration: central coordinator across Ceph client/mon/mds/osd layers, fscache, fscrypt, debugfs, workqueues, subvolume-metrics cache, and VFS fs_context/superblock APIs.
Risks/study notes: mount-source parsing supports two syntaxes with fallback; remount only updates a narrow option subset; shutdown logic waits on dirty folios and blocker counters before `kill_anon_super`. Cache init/unwind order matters, and `compare_mount_options` relies on a memcmp boundary in `struct ceph_mount_options`.

## `sources/bpf-next/fs/ceph/super.h`
Purpose: main CephFS internal header defining mount flags, client/inode/cap/snapshot structures, helpers, and cross-file prototypes.
Key symbols: `ceph_mount_options`, `ceph_fs_client`, `ceph_inode_info`, `ceph_cap`, `ceph_cap_snap`, `ceph_snap_realm`, mount-state enums, mount-option bit macros, inode flag/work-bit macros, and a large set of helper inlines/prototypes.
Dependencies/integration: this is the type nexus for nearly all CephFS `.c` files; it bridges VFS, netfs, fscrypt, fscache, quota, cap, snap, and debugfs subsystems.
Risks/study notes: many correctness rules are implicit in comments: memcmp-safe prefix in `ceph_mount_options`, immutable `i_subvolume_id` once set, pending capsnap detection, reserved inode-number filtering, and lock expectations around caps/xattrs/snap realms. Study this file first before tracing CephFS codepaths.

## `sources/bpf-next/fs/ceph/util.c`
Purpose: small Ceph layout and flag translation helpers.
Key symbols: `ceph_file_layout_is_valid`, legacy layout converters, `ceph_flags_to_mode`, and `ceph_caps_for_mode`.
Dependencies/integration: depends on Ceph layout/file-mode constants from `<linux/ceph/types.h>` and is used by open/cap paths elsewhere.
Risks/study notes: layout validation enforces stripe/object alignment and nonzero fields; `ceph_flags_to_mode` has conditional handling for `O_DIRECTORY` and `O_LAZY`, so behavior can vary with build environment.

## `sources/bpf-next/fs/ceph/xattr.c`
Purpose: CephFS xattr implementation, including synthetic `ceph.*` virtual xattrs, cached real xattr decoding/encoding, and MDS-backed set/get/list operations.
Key symbols: virtual xattr tables (`ceph_dir_vxattrs`, `ceph_file_vxattrs`, `ceph_common_vxattrs`), cached xattr RB-tree helpers (`__set_xattr`, `__get_xattr`, `__build_xattrs`, `__ceph_build_xattrs_blob`), public ops (`__ceph_getxattr`, `ceph_listxattr`, `__ceph_setxattr`), and security/ACL context helpers.
Dependencies/integration: uses caps and getattr from Ceph inode state, MDS requests for synchronous fallback, quota/snaprealm state for some `ceph.*` attributes, fscrypt/security hooks, and the exported `ceph_xattr_handlers`.
Risks/study notes: dual fast path vs sync path is important: local mutation only happens with exclusive xattr caps and bounded blob size, otherwise it round-trips to MDS. Lock-dropping/retry in `__build_xattrs` and `__ceph_setxattr` is subtle, and security-label access during trace fill explicitly guards against deadlock with `-EBUSY`.

## `sources/bpf-next/fs/char_dev.c`
Purpose: generic kernel character-device number registry and `cdev` lifetime/open plumbing.
Key symbols: major registry (`chrdevs`, `__register_chrdev_region`, `__unregister_chrdev_region`, `find_dynamic_major`), public region APIs, `cdev_add/del/init/alloc`, `cdev_device_add/del`, inode-to-cdev open path (`chrdev_open`), and `kobj_map` lookup.
Dependencies/integration: core VFS/kobject/module infrastructure; exports standard char-device APIs used by drivers and modules.
Risks/study notes: two-level object lifetime exists: number reservation and `cdev` kobject registration are separate. `chrdev_open` must handle races when `inode->i_cdev` is installed concurrently, and `cdev_del` only prevents new opens, not existing file ops.

## `sources/bpf-next/fs/coda/Kconfig`
Purpose: Kconfig entry for enabling the Coda client filesystem.
Key symbols/configuration: `CONFIG_CODA_FS` is `tristate`, depends on `INET`, and documents userspace/Venus requirements plus module name `coda`.
Dependencies/integration: build gating for the whole `fs/coda` subtree.
Risks/study notes: help text makes clear this is client-only kernel support and requires userspace components; no hidden selects or advanced config logic here.

## `sources/bpf-next/fs/coda/Makefile`
Purpose: build manifest for the Coda filesystem objects.
Key symbols/configuration: `obj-$(CONFIG_CODA_FS) += coda.o`, object list for `coda-objs`, and conditional `sysctl.o` inclusion under `CONFIG_SYSCTL`.
Dependencies/integration: directly mirrors module composition; commented `ccflags-y` shows dormant debug build option.
Risks/study notes: useful for mapping subsystem boundaries quickly; no generated sources or unusual tooling.

## `sources/bpf-next/fs/coda/cache.c`
Purpose: permission-cache epoching plus dentry/inode invalidation helpers for Coda.
Key symbols: global `permission_epoch`, per-inode permission cache ops (`coda_cache_enter/check/clear_inode/clear_all`), and subtree invalidation helpers (`coda_flag_children`, `coda_flag_inode_children`).
Dependencies/integration: depends on `coda_inode_info` cached fields and flagging via `coda_flag_inode`; used by permission/revalidation paths in directory code.
Risks/study notes: cache validity is keyed by current fsuid and global epoch only, so it is intentionally coarse. Child-flag propagation walks `d_children` under parent `d_lock` with RCU; invalidation is flag-based and completed later by dentry/inode revalidation paths.

## `sources/bpf-next/fs/coda/cnode.c`
Purpose: Coda inode instantiation/lookup and fid-to-inode mapping.
Key symbols: `coda_fill_inode`, `coda_iget`, `coda_cnode_make`, `coda_replace_fid`, `coda_fid_to_inode`, `coda_cnode_makectl`, and `coda_ftoc`. `iget5_locked` uses Coda fid equality/hash rather than plain inode number.
Dependencies/integration: depends on Venus `getattr`, inode/file op tables from other Coda files, and `coda_inode_info.c_fid`.
Risks/study notes: inode type changes force inode hash removal and retry; `coda_replace_fid` comments acknowledge missing locking around fid replacement. `.CONTROL` is a synthetic inode created without consulting Venus.

## `sources/bpf-next/fs/coda/coda_cache.h`
Purpose: declarations for Coda permission-cache and child-invalidation helpers.
Key symbols: `coda_cache_enter`, `coda_cache_clear_inode`, `coda_cache_clear_all`, `coda_cache_check`, `coda_flag_inode_children`.
Dependencies/integration: shared header for `cache.c` consumers.
Risks/study notes: minimal surface area; behavior details live in `cache.c`.

## `sources/bpf-next/fs/coda/coda_fs_i.h`
Purpose: Coda private inode/file structures and core flags.
Key symbols: `struct coda_inode_info` with fid, permission-cache fields, flags, mapcount, and `c_lock`; `struct coda_file_info` with container file, mmap count, and access-intent support; flags `C_VATTR`, `C_FLUSH`, `C_DYING`, `C_PURGE`.
Dependencies/integration: embedded `struct inode vfs_inode`; included by most Coda implementation files.
Risks/study notes: header comment states which fields are protected by `c_lock` and which are immutable; that lock contract is important for later directory/file code.

## `sources/bpf-next/fs/coda/coda_int.h`
Purpose: small internal declarations for module-global Coda state and init/fsync helpers.
Key symbols: `coda_fs_type`, timeout/fake-statfs globals, inode-cache init/destroy, `coda_fsync`, and optional sysctl init/cleanup wrappers.
Dependencies/integration: mostly glue between module init code and other Coda compilation units.
Risks/study notes: tiny header, but it shows `CONFIG_SYSCTL` is the only notable compile-time variation here.

## `sources/bpf-next/fs/coda/coda_linux.c`
Purpose: generic Coda helper conversions between Linux/Venus representations plus misc helpers.
Key symbols: `coda_f2s`, `coda_iscontrol`, `coda_flags_to_cflags`, `coda_inode_type`, `coda_vattr_to_iattr`, and `coda_iattr_to_vattr`.
Dependencies/integration: bridges Linux inode/iattr/timespec types and Coda protocol structs (`coda_vattr`, `coda_timespec`, open flags).
Risks/study notes: `coda_f2s` returns a static buffer, so it is only safe for transient logging. Attribute conversion intentionally uses `-1` sentinel semantics from BSD/Coda userspace.

## `sources/bpf-next/fs/coda/coda_linux.h`
Purpose: central Coda internal header for operation tables, helpers, and inode/fid accessors.
Key symbols: external op-table declarations, helper prototypes, `ITOC`, `coda_i2f`, `coda_i2s`, and inline `coda_flag_inode`.
Dependencies/integration: included across Coda source files; ties VFS callbacks to shared helpers and private inode state.
Risks/study notes: `coda_flag_inode` is the common invalidation primitive used throughout revalidation and cache purge paths.

## `sources/bpf-next/fs/coda/coda_psdev.h`
Purpose: interface between kernel Coda filesystem code and the Venus userspace cache manager.
Key symbols: `CODA_PSDEV_MAJOR`, `MAX_CODADEVS`, request struct `upc_req`, communication channel `venus_comm`, `coda_vcp`, and the full set of Venus upcall/downcall prototypes.
Dependencies/integration: this is the protocol boundary for lookup/open/create/access/fsync/statfs/access-intent and downcall invalidation.
Risks/study notes: request sizing/comments show a constrained message ABI; `venus_comm` serializes pending/processing requests with waitqueues and mutexes, so it is the place to study userspace interaction semantics.

## `sources/bpf-next/fs/coda/dir.c`
Purpose: Coda directory inode/file operations, permission checks, dentry revalidation, inode revalidation, and Venus-directory iteration fallback.
Key symbols: lookup/create/mkdir/link/symlink/unlink/rmdir/rename handlers, `coda_permission`, `coda_venus_readdir`, `coda_readdir`, dentry ops (`coda_dentry_revalidate`, `coda_dentry_delete`), and `coda_revalidate_inode`.
Dependencies/integration: relies heavily on Venus RPCs, permission cache from `cache.c`, inode flagging helpers, and synthetic `.CONTROL` handling.
Risks/study notes: invalidation is cooperative and flag-based (`C_PURGE`, `C_FLUSH`, `C_VATTR`); dentry revalidation may pretend valid if still referenced, deferring purge. Directory iteration can proxy either a normal container `iterate_dir` or Venus dirent format parsing, with explicit sanity checks on record lengths.

## `sources/bpf-next/fs/coda/file.c`
Purpose: Coda regular-file operations, forwarding I/O to a host/container file returned by Venus while keeping Coda inode state coherent.
Key symbols: read/write/splice wrappers with `venus_access_intent`, mmap trampoline via `coda_vm_ops`, `coda_open`, `coda_release`, and `coda_fsync`.
Dependencies/integration: uses `coda_file_info.cfi_container` as the backing file, private mmap refcounting against `coda_inode_info.c_mapcount`, and Venus open/close/fsync/access-intent RPCs.
Risks/study notes: mmap is the trickiest part: it temporarily redirects `f_mapping`, tracks shared host mappings, and wraps host `vm_ops` to release the Coda file later. Write path manually mirrors size/blocks/mtime into the Coda inode after container writes, so coherence depends on that forwarding path being used consistently.
