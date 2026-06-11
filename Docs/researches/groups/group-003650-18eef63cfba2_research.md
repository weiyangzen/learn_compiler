## `sources/bpf-next/fs/orangefs/orangefs-utils.c`
- Purpose: OrangeFS VFS utility layer for mapping op types to `fs_id`, translating inode attrs/perms/types, syncing inode attrs via `GETATTR`/`SETATTR`, stale-inode detection, and protocol-error normalization.
- Important symbols: `fsid_of_op()`, `orangefs_inode_getattr()`, `orangefs_inode_setattr()`, `orangefs_inode_check_changed()`, `orangefs_normalize_to_errno()`, `ORANGEFS_util_translate_mode()`, helpers for flags/perms/type conversion.
- Dependencies/integration: consumes `struct orangefs_kernel_op_s` request/response layouts from protocol/dev headers; updates VFS inode fields and calls `service_operation()`, `op_alloc()`, `op_release()`, `write_inode_now()`.
- Risks/study notes: `fsid_of_op()` must be kept in sync with new op types or `ORANGEFS_FS_ID_NULL` leaks through; `orangefs_inode_getattr()` has lock/retry logic worth tracing carefully; regular-file block accounting looks suspicious (`i_blkbits = ffs(blksize)` and `i_blocks` formula appears off for 512-byte multiples); stale detection invalidates mismatched type/symlink target by making the inode bad.

## `sources/bpf-next/fs/orangefs/protocol.h`
- Purpose: core OrangeFS kernel/userspace protocol and ABI header: object handles, attr flags/masks, errno encoding, xattr limits, ioctl numbers, request-related constants, and shared structs.
- Important symbols: `struct orangefs_khandle`, `struct orangefs_object_kref`, `struct ORANGEFS_sys_attr_s`, ORANGEFS error-bit macros, permission bits, attr masks like `ORANGEFS_ATTR_SYS_ALL_NOHINT`, ioctl enum values, `ORANGEFS_KERNEL_PROTO_VERSION`.
- Dependencies/integration: included broadly by OrangeFS implementation files; defines fixed-width values used by request/response structs in `upcall.h` and by error decoding in `orangefs-utils.c`.
- Risks/study notes: ABI stability is a dominant concern here; comments explicitly call out 32/64-bit compatibility and structure sizing; `ORANGEFS_khandle_cmp()` assumes the bytewise ordering noted in the comment; `ORANGEFS_sys_attr_s` still contains native pointers, so any cross-boundary use of that struct needs careful companion sanitization.

## `sources/bpf-next/fs/orangefs/super.c`
- Purpose: OrangeFS superblock, mount, remount, export-fh, inode-cache, and fs-context implementation.
- Important symbols: `orangefs_fs_param_spec`, `orangefs_parse_param()`, `orangefs_remount()`, `orangefs_get_tree()`, `orangefs_fill_sb()`, `orangefs_kill_sb()`, `orangefs_encode_fh()`, `orangefs_fh_to_dentry()`, inode cache ctor/init/finalize.
- Dependencies/integration: ties VFS mount flow to OrangeFS userspace via `ORANGEFS_VFS_OP_FS_MOUNT`, `FS_UMOUNT`, `FEATURES`, `STATFS`; depends on `orangefs_iget()`, xattr handlers, dentry ops, request mutex/list globals.
- Risks/study notes: mount success is coupled to userspace service availability; `orangefs_get_tree()` mutates userspace mount state before `sget_fc()` completes and compensates with explicit unmounts on failure; export handles serialize a 16-byte khandle plus `fs_id`; feature-query failure after a successful mount path is a good place to inspect for cleanup behavior.

## `sources/bpf-next/fs/orangefs/symlink.c`
- Purpose: defines the OrangeFS symlink inode-operations table.
- Important symbols: `orangefs_symlink_inode_operations` with `simple_get_link`, `orangefs_setattr`, `orangefs_getattr`, `orangefs_listxattr`, `orangefs_permission`, `orangefs_update_time`.
- Dependencies/integration: plugs OrangeFS generic inode/xattr/permission paths into VFS symlink handling.
- Risks/study notes: minimal file, but it shows symlinks are handled through the common OrangeFS metadata/xattr machinery rather than a symlink-specific implementation.

## `sources/bpf-next/fs/orangefs/upcall.h`
- Purpose: sanitized upcall ABI definitions for kernel-to-userspace OrangeFS requests.
- Important symbols: per-op request structs like `orangefs_getattr_request_s`, `orangefs_setxattr_request_s`, `orangefs_fs_mount_request_s`; `enum orangefs_param_request_op`; top-level `struct orangefs_upcall_s`.
- Dependencies/integration: `service_operation()` and OrangeFS op allocation/fill paths populate these layouts; request union members match `op->upcall.req.*` accesses throughout the OrangeFS code.
- Risks/study notes: explicit padding fields show this header is trying to freeze layout across architectures; the request union is central to op-type dispatch and must stay aligned with the operation enum definitions elsewhere; embedded `ORANGEFS_sys_attr_s` brings pointer-bearing fields into request structs, so compatibility depends on the surrounding sanitization discipline.

## `sources/bpf-next/fs/orangefs/waitqueue.c`
- Purpose: submits OrangeFS ops to the daemon-facing request queue, waits for matching downcalls, handles retries, purges, cancellation, and interrupted cleanup.
- Important symbols: `service_operation()`, `purge_waiting_ops()`, `orangefs_cancel_op_in_progress()`, `wait_for_matching_downcall()`, `orangefs_clean_up_interrupted_operation()`.
- Dependencies/integration: depends on global request queue/list locks, request mutex, in-progress hash table, op state bits, completion objects, daemon liveness checks, and `orangefs_normalize_to_errno()`.
- Risks/study notes: this is the core OrangeFS sync point and state machine; behavior differs for `ORANGEFS_OP_NO_MUTEX`, `PRIORITY`, `INTERRUPTIBLE`, and `WRITEBACK`; failures are converted into queue/list cleanup based on exact op state; retry-on-`-EAGAIN` is limited indirectly by purge-count handling, so purge semantics matter.

## `sources/bpf-next/fs/orangefs/xattr.c`
- Purpose: OrangeFS VFS xattr implementation, including get/set/remove/list and a small inode-local xattr cache.
- Important symbols: `orangefs_inode_getxattr()`, `orangefs_inode_setxattr()`, `orangefs_inode_removexattr()`, `orangefs_listxattr()`, `find_cached_xattr()`, default xattr handler table.
- Dependencies/integration: issues `GETXATTR`/`SETXATTR`/`REMOVEXATTR`/`LISTXATTR` service ops, uses `orangefs_inode->xattr_sem` and `xattr_cache`, integrates with VFS xattr handlers and namespace constants.
- Risks/study notes: negative caching is implemented with `length = -1`; `listxattr(size==0)` intentionally returns a rough upper bound, not an exact byte count; reserved-key filtering hides `system.pvfs2.*` names from listings; cache mutation under the read side of `xattr_sem` in `getxattr()` is worth close scrutiny for concurrency correctness.

## `sources/bpf-next/fs/overlayfs/Kconfig`
- Purpose: build-time feature switches for overlayfs.
- Important symbols/config: `OVERLAY_FS`, `OVERLAY_FS_REDIRECT_DIR`, `OVERLAY_FS_REDIRECT_ALWAYS_FOLLOW`, `OVERLAY_FS_INDEX`, `OVERLAY_FS_NFS_EXPORT`, `OVERLAY_FS_XINO_AUTO`, `OVERLAY_FS_METACOPY`, `OVERLAY_FS_DEBUG`.
- Dependencies/integration: feature options gate runtime behaviors implemented in the overlayfs sources here; `NFS_EXPORT` depends on `INDEX` and excludes `METACOPY`; `METACOPY` selects redirect support.
- Risks/study notes: many options explicitly warn about backward-incompatible on-disk semantics, especially redirects, index, NFS export, and metacopy; `XINO_AUTO` trades inode-number compatibility for a unified address space.

## `sources/bpf-next/fs/overlayfs/Makefile`
- Purpose: overlayfs object composition for kernel build.
- Important symbols/config: `obj-$(CONFIG_OVERLAY_FS) += overlay.o` and `overlay-objs := super.o namei.o util.o inode.o file.o dir.o readdir.o copy_up.o export.o params.o xattrs.o`.
- Dependencies/integration: shows this subset participates in a larger overlayfs module with inode/file/dir/copy-up/export split.
- Risks/study notes: useful as a map of subsystem boundaries; `copy_up.c`, `dir.c`, `export.c`, `file.c`, and `inode.c` are core pieces rather than optional helpers.

## `sources/bpf-next/fs/overlayfs/copy_up.c`
- Purpose: implements overlayfs copy-up of data and metadata from lower to upper layers, including temp-file/workdir strategies, origin/index bookkeeping, xattr/ACL/fileattr preservation, metacopy, and fs-verity-related state.
- Important symbols: `ovl_copy_xattr()`, `ovl_copy_up_file()`, `ovl_copy_fileattr()`, `ovl_encode_real_fh()`, `ovl_copy_up_ctx`, `ovl_copy_up_workdir()`, `ovl_copy_up_tmpfile()`, `ovl_need_meta_copy_up()`, `ovl_copy_up_meta_inode_data()`, public entry points `ovl_maybe_copy_up()`, `ovl_copy_up()`, `ovl_copy_up_with_data()`.
- Dependencies/integration: deeply tied to overlayfs inode/dentry/index/xattr helpers, security hooks, exportfs FH encoding, workdir/indexdir handling, and write-credential overrides.
- Risks/study notes: copy-up correctness depends on ordering: data before metadata/xattrs to avoid capability loss, then origin/metacopy/index updates; sparse-file handling optimizes via `SEEK_DATA`; this file is central to redirect/index/metacopy semantics; `ovl_set_origin_fh()` visibly dereferences `fh->buf` even though callers may pass `fh == NULL`, which looks like a concrete null-deref hazard.

## `sources/bpf-next/fs/overlayfs/dir.c`
- Purpose: overlayfs directory mutation layer for create/mkdir/mknod/symlink/link/unlink/rmdir/rename/tmpfile, plus whiteout, opaque-dir, redirect, temp-entry, and cleanup handling.
- Important symbols: `ovl_cleanup()`, `ovl_whiteout()`, `ovl_create_real()`, `ovl_create_temp()`, `ovl_set_opaque()`, `ovl_instantiate()`, `ovl_create_over_whiteout()`, `ovl_remove_upper()`, `ovl_remove_and_whiteout()`, `ovl_set_redirect()`, `ovl_rename()`, `ovl_tmpfile()`, `ovl_dir_inode_operations`.
- Dependencies/integration: coordinates upper/workdir/index transitions, ACL/security hooks, credential overrides, rename helpers, and copy-up paths from `copy_up.c`.
- Risks/study notes: the file is dominated by race-sensitive rename/whiteout/opaque logic and restarts on `-ESTALE`/`-ECHILD`-style conditions; redirects are bounded by `redirect_max` and can deliberately force `-EXDEV`; many operations are split between overlay-visible state updates and real upper/workdir manipulations, so tracing lock/write ordering is important.

## `sources/bpf-next/fs/overlayfs/export.c`
- Purpose: overlayfs exportfs/NFS-handle encode/decode logic, including lower-vs-upper FH selection, connectability checks, ancestor copy-up for decodable lower handles, and reconstruction of overlay dentries from real dentries or index entries.
- Important symbols: `ovl_check_encode_origin()`, `ovl_connect_layer()`, `ovl_dentry_to_fid()`, `ovl_encode_fh()`, `ovl_lookup_real_inode()`, `ovl_lookup_real_ancestor()`, `ovl_lookup_real()`, `ovl_fh_to_dentry()`, `ovl_export_operations`, `ovl_export_fid_operations`.
- Dependencies/integration: relies on indexdir/origin xattrs, copy-up, lower-layer metadata, inode cache lookup, and FH encoding from `copy_up.c`.
- Risks/study notes: encode can trigger copy-up as a side effect to guarantee future decode; `fh_to_parent()` is intentionally unsupported and warns to use `no_subtree_check`; the connectable-layer logic is one of the more subtle overlayfs invariants because redirects and non-indexed uppers constrain whether lower file handles can be decoded back into connected overlay dentries.

## `sources/bpf-next/fs/overlayfs/file.c`
- Purpose: overlayfs regular-file operations layer that opens backing files, forwards I/O to lower/upper real files, switches to upper after copy-up, and preserves overlay-visible metadata semantics.
- Important symbols: `ovl_open_realfile()`, `ovl_real_file_path()`, `ovl_real_file()`, `ovl_open()`, `ovl_read_iter()`, `ovl_write_iter()`, `ovl_splice_read()`, `ovl_splice_write()`, `ovl_fsync()`, `ovl_fallocate()`, `ovl_copyfile()`, `ovl_remap_file_range()`, `ovl_file_operations`.
- Dependencies/integration: depends on copy-up checks, realpath resolution, backing-file helpers, overlay credential switching, and inode attribute refresh in `inode.c`.
- Risks/study notes: `struct ovl_file` caches both original real file and lazily-opened upper file to survive later copy-up/metacopy transitions; writes/fallocate/remap update overlay attrs and often clear/set privileges on the real file first; fsync intentionally avoids syncing lower data in cases that could yield read-only errors.

## `sources/bpf-next/fs/overlayfs/inode.c`
- Purpose: overlayfs inode-level behavior: setattr/getattr/permission/link/ACL/fileattr handling, inode-number mapping, inode cache lookup/creation, and overlay nlink accounting.
- Important symbols: `ovl_setattr()`, `ovl_getattr()`, `ovl_permission()`, `ovl_get_acl_path()/do_ovl_get_acl()`, `ovl_set_acl()`, `ovl_fileattr_get()/set()`, `ovl_map_dev_ino()`, `ovl_map_ino()`, `ovl_set_nlink_upper()/lower()`, `ovl_get_nlink()`, `ovl_get_inode()`.
- Dependencies/integration: bridges overlay-visible inode state with real upper/lower dentries, fileattr/xattr helpers, ACL/security hooks, copy-up, and xino/index configuration.
- Risks/study notes: inode identity is intentionally complex: samefs/xino/index/origin state all affect `st_dev`/`st_ino` stability; indexed hardlink accounting is stored in xattrs with `U±n` / `L±n` formats; inode cache keys may use upper or lower real inode depending on copy-up/index rules, and `ovl_verify_inode()` is the main stale-alias guard.
