## `sources/bpf-next/fs/overlayfs/namei.c`
Purpose: overlayfs pathname lookup, origin/index file-handle verification, redirect/metacopy resolution, and construction of overlay dentries/inodes during lookup.

- Important symbols:
  - `struct ovl_lookup_data` carries mutable lookup state across layers: current `name`, redirect strings, `metacopy`, `opaque`, `xwhiteouts`, `stop`, and whether redirects are absolute.
  - `ovl_check_fb_len()`, `ovl_get_fh()`, `ovl_decode_real_fh()`, `ovl_check_origin_fh()` implement overlay file-handle validation/decoding for origin and index xattrs.
  - `ovl_lookup_single()` and `ovl_lookup_layer()` perform per-component lookup, detect whiteouts, opaque dirs, metacopy markers, redirect xattrs, trap inodes, and casefold mismatches.
  - `ovl_lookup_layers()` is the main merge algorithm: probes upper first, then lower layers, tracks verified origin/index, handles absolute redirects into root, deferred lowerdata lookup, and inode creation via `ovl_get_inode()`.
  - `ovl_verify_index()`, `ovl_lookup_index()`, `ovl_index_upper()` validate and resolve index directory entries used for NFS export / hardlink consistency.
  - `ovl_verify_lowerdata()` lazily resolves data-only lower layers and optionally validates fs-verity digests.
- Configuration-sensitive behavior:
  - Redirect following is gated by `ovl_redirect_follow(ofs)`.
  - Metacopy resolution is rejected when `config.metacopy` is off.
  - Index/origin verification paths depend on `config.index`, `config.nfs_export`, `config.uuid`, `numdatalayer`, and `verity_mode`.
  - Casefold consistency is enforced against `ofs->casefold`.
- Dependencies:
  - Heavy use of helpers from `overlayfs.h`/`util.c`: xattr accessors, `ovl_path_is_whiteout()`, `ovl_check_metacopy_xattr()`, `ovl_get_redirect_xattr()`, `ovl_get_inode()`, `ovl_dentry_*` flag helpers, `ovl_validate_verity()`.
  - Uses VFS/exportfs primitives: `lookup_one_unlocked()`, `exportfs_decode_fh()`, `vfs_path_lookup()`, `d_splice_alias()`.
- Integration role:
  - Core of overlay object discovery. It bridges mount-time layer metadata with runtime dentries and determines whether a path resolves to upper data, lower data, a merged directory, or a stale/orphaned index entry.
- Risks:
  - Redirect/metacopy semantics are security-sensitive; the code explicitly warns that following them can bypass lower permission checks if upper is untrusted.
  - Absolute redirects and lazy lowerdata create complex control flow; bugs here could mis-resolve data or stale origins.
  - Index/origin verification has many “best effort” fallbacks (`-ESTALE` often downgraded), so correctness depends on feature combinations.
  - Concurrency is subtle around lazy lowerdata publication and dentry/inode flags.
- Study notes:
  - Trace `ovl_lookup()` -> `ovl_lookup_layers()` first; most other functions support that path.
  - Keep three concepts separate: path lookup result, origin fh verification, and data-only lowerdata resolution.
  - Watch how `d->metacopy`, `d->redirect`, and `ctx->origin_path/index` interact; they drive whether the final inode points to upper, lower metadata, or separate lower data.

## `sources/bpf-next/fs/overlayfs/overlayfs.h`
Purpose: central internal header defining overlayfs enums, on-disk formats, helper wrappers around VFS operations, and cross-file function contracts.

- Important symbols/config:
  - Enums for xattrs (`enum ovl_xattr`), inode flags (`OVL_IMPURE`, `OVL_UPPERDATA`, `OVL_HAS_DIGEST`), entry flags, redirect/uuid/xino/verity/fsync modes.
  - On-disk ABI structs:
    - `struct ovl_fb` and `struct ovl_fh` define overlay file-handle wire format.
    - `struct ovl_metacopy` defines metacopy xattr layout including optional fs-verity digest.
  - Inline config helpers such as `ovl_redirect_follow()`, `ovl_origin_uuid()`, `ovl_force_readonly()`, `ovl_allow_offline_changes()`, `ovl_same_fs()`, `ovl_same_dev()`.
  - VFS wrapper helpers (`ovl_do_create`, `ovl_do_rename`, `ovl_do_getxattr`, `ovl_setxattr`, etc.) consistently apply upper mount idmaps and debug tracing.
  - `struct ovl_inode_params` is the constructor payload for `ovl_get_inode()`.
- Dependencies:
  - Includes Linux VFS/xattr/ACL/fsverity headers and `ovl_entry.h`.
  - Exposes declarations implemented across `namei.c`, `readdir.c`, `util.c`, `copy_up.c`, `super.c`, `xattrs.c`, etc.
- Integration role:
  - This is the internal contract surface of overlayfs. It ties together mount parsing, lookup, copy-up, export, xattr handling, and inode lifecycle with shared enums and helper semantics.
- Risks:
  - File-handle and metacopy structs are ABI-like on-disk formats; changes would impact interoperability and backward compatibility.
  - Many inline helpers encode policy assumptions; subtle changes here would fan out widely across the subsystem.
  - Wrapper functions implicitly depend on correct upper/lower selection and mount idmapping.
- Study notes:
  - Use this header as a map of subsystem boundaries.
  - The mode enums and inline predicates explain most feature gating seen in the `.c` files.
  - The distinction between `UPPER`, `MERGE`, and `ORIGIN` path types is foundational for understanding lookup and readdir behavior.

## `sources/bpf-next/fs/overlayfs/ovl_entry.h`
Purpose: defines the core private data structures stored in overlay superblocks, dentries, inodes, layers, and lower stacks.

- Important symbols:
  - `struct ovl_config` stores parsed mount options: layer paths plus booleans/modes for permissions, redirect, index, uuid, nfs_export, xino, metacopy, userxattr, fsync.
  - `struct ovl_sb` models unique underlying superblocks with pseudo-dev and `bad_uuid` tracking.
  - `struct ovl_layer` models each upper/lower/data layer, including cloned mount, trap inode, fsid, and xwhiteout presence.
  - `struct ovl_path` pairs a layer with a dentry.
  - `struct ovl_entry` is the variable-sized lower stack attached to overlay dentries/inodes.
  - `struct ovl_fs` is the superblock-private global state: layers, workdirs, feature flags, whiteout cache, xino state, casefold mode, creator creds.
  - `struct ovl_inode` stores per-inode overlay metadata: dir cache or lowerdata redirect, redirect string, versioning, flags, upper alias, lower stack pointer, mutex.
- Dependencies:
  - Used by nearly every overlayfs source file through `overlayfs.h`.
  - Relies on kernel dentry/inode/mount types and flexible-array helpers.
- Integration role:
  - These structs are the backbone of overlayfs runtime identity. Lookup populates them, readdir consults them, and mount setup initializes the global `ovl_fs`.
- Risks:
  - `struct ovl_entry`/`struct ovl_inode` have concurrency-sensitive fields (`__upperdentry`, lowerdata publication, `version`, `flags`).
  - `ovl_free_fs()` relies on layout comments such as `mnt` being first in `struct ovl_layer`.
  - Unioned storage in `struct ovl_inode` means dir/file code paths must not cross.
- Study notes:
  - Understand `ovl_fs` first, then `ovl_layer`, then `ovl_entry`; most control flow moves through that hierarchy.
  - `OVL_FS()`, `OVL_I()`, `OVL_E()` are the main access macros used throughout the subsystem.
  - `numlayer`, `numdatalayer`, and `numfs` are distinct and matter for xino, redirects, and lowerdata behavior.

## `sources/bpf-next/fs/overlayfs/params.c`
Purpose: mount parameter definition, parsing, normalization, validation, fs_context lifecycle, and mount-option rendering for overlayfs.

- Important symbols/configuration:
  - Module parameters define global defaults: `redirect_dir`, `redirect_always_follow`, `xino_auto`, `index`, `nfs_export`, `metacopy`.
  - `ovl_parameter_spec[]` declares supported fsopen/mount parameters including `lowerdir`, `lowerdir+`, `datadir+`, `upperdir`, `workdir`, `redirect_dir`, `index`, `uuid`, `nfs_export`, `xino`, `metacopy`, `verity`, `fsync`, `volatile`, `override_creds`.
  - `ovl_parse_param_split_lowerdirs()` implements lowerdir syntax with `:` for merged lowers and `::` transitions to data-only layers.
  - `ovl_mount_dir_check()` enforces directory-ness, casefold consistency, upper writability, stack ordering, and maximum depth.
  - `ovl_fs_params_verify()` resolves feature dependencies/conflicts:
    - `metacopy` requires redirect-on.
    - `nfs_export` depends on `index` and conflicts with `metacopy`/`verity`.
    - `userxattr` disables redirect/metacopy defaults.
    - trusted-xattr-requiring features need `CAP_SYS_ADMIN` unless `userxattr`.
  - `ovl_show_options()` reconstructs effective mount options.
- Dependencies:
  - Uses `fs_context`, `fs_parser`, VFS path lookup, and overlay helpers like `ovl_dentry_casefolded()`, `ovl_dentry_weird()`, `ovl_force_readonly()`, `ovl_should_sync()`.
  - Cooperates with `super.c` via `ovl_fill_super()` and `ovl_free_fs()`.
- Integration role:
  - This file is the policy front door for overlayfs mounts. It shapes `struct ovl_config` before `super.c` consumes it and preserves user-visible mount option reporting.
- Risks:
  - Lowerdir parsing is tricky; escaped colons and `::` semantics are easy to mis-handle.
  - Several defaults are function-returning helpers, but `ovl_init_fs_context()` assigns `ofs->config.index = ovl_index_def;` and `nfs_export = ovl_nfs_export_def;` without calling them; that stands out as worth verifying in context.
  - Option conflict resolution sometimes silently downgrades features, which can surprise callers.
- Study notes:
  - Read `ovl_parse_param()` and `ovl_fs_params_verify()` together; parsing and validation are intentionally split.
  - The distinction between legacy `lowerdir=` and incremental `lowerdir+/datadir+` is important for show-options and ordering rules.
  - `override_creds` is security-relevant: it swaps the stored creator creds used later by `with_ovl_creds`.

## `sources/bpf-next/fs/overlayfs/params.h`
Purpose: small header for mount-parameter parsing state and exported parameter helpers.

- Important symbols:
  - `struct ovl_opt_set` tracks which options were explicitly set, letting validation distinguish user intent from defaults.
  - `OVL_MAX_STACK` sets an overlay layer cap of 500.
  - `struct ovl_fs_context_layer` stores a lower-layer path plus its string form.
  - `struct ovl_fs_context` accumulates parsed mount state: upper/work paths, lower array, counts, explicit-option set, raw `lowerdir_all`, and casefold initialization state.
  - Prototypes for `ovl_init_fs_context()`, `ovl_free_fs()`, `ovl_fs_params_verify()`, `ovl_show_options()`, `ovl_xino_mode()`.
- Dependencies:
  - Consumed by `params.c` and `super.c`.
  - Uses `fs_context`/`fs_parser` types.
- Integration role:
  - Defines the transient state object passed from fs_context parsing into superblock construction.
- Risks:
  - `nr` includes data-only layers; callers must use `nr_data` carefully to avoid off-by-one/role confusion.
  - Explicit-option tracking directly affects conflict-resolution behavior.
- Study notes:
  - This header is mostly about mount-time state, not runtime overlay objects.
  - `OVL_MAX_STACK` influences validation, fsid sizing, and xino bit calculations elsewhere.

## `sources/bpf-next/fs/overlayfs/readdir.c`
Purpose: merged directory iteration, readdir caching, whiteout/xwhiteout filtering, and inode-number translation for overlay directories.

- Important symbols:
  - `struct ovl_cache_entry` stores a merged dir entry plus canonicalized comparison name, real/remapped inode numbers, whiteout markers, and rb/list links.
  - `struct ovl_dir_cache` caches a full merged directory listing with version-based invalidation.
  - `ovl_fill_merge()`, `ovl_dir_read_merged()`, `ovl_cache_get()` build and cache merged results across upper/lower layers.
  - `ovl_casefold()` and rb-tree comparison logic deduplicate entries under casefolded layers.
  - `ovl_cache_update()` resolves delayed `d_ino` values, detects stale/xwhiteout entries, and remaps lower inode numbers via xino/fsid policy.
  - `ovl_iterate()`, `ovl_iterate_merged()`, `ovl_iterate_real()` choose between merged iteration and direct real-dir passthrough.
  - Maintenance helpers: `ovl_check_empty_dir()`, `ovl_cleanup_whiteouts()`, `ovl_check_d_type_supported()`, `ovl_workdir_cleanup()`, `ovl_indexdir_cleanup()`.
- Dependencies:
  - Uses `ovl_path_next()`, `ovl_path_type()`, `ovl_dentry_upper()`, `ovl_layer_lower()`, `ovl_is_whiteout()`, xattr helpers, cleanup helpers, and versioning from `util.c`/`namei.c`.
  - Relies on kernel rbtree/list primitives and `iterate_dir()`.
- Integration role:
  - Provides the merged directory view userspace sees and also powers mount-time cleanup of work/index directories.
- Risks:
  - Correctness depends on cache versioning (`ovl_inode_version_get()`), whiteout recognition, and xino remapping.
  - Casefold deduplication introduces alternate comparison names and ownership of temporary folded buffers.
  - Workdir/index cleanup is destructive; verification paths must distinguish stale/orphan/incompatible entries accurately.
- Study notes:
  - Separate “merged directory cache” from “impure upper-only cache”; they serve different paths.
  - `ovl_cache_update()` is key for understanding why readdir inode numbers can differ from underlying real inodes.
  - The last layer is treated specially to keep offsets more stable.

## `sources/bpf-next/fs/overlayfs/super.c`
Purpose: overlayfs superblock construction/destruction, layer/work/index setup, overlap checks, root inode creation, and filesystem registration.

- Important symbols/configuration:
  - Dentry ops: `ovl_d_real()` resolves metadata/data real dentries, including lazy lowerdata lookup for metacopy; `ovl_dentry_revalidate*()` propagates revalidation to real upper/lower dentries.
  - Inode lifecycle: `ovl_alloc_inode()`, `ovl_free_inode()`, `ovl_destroy_inode()`.
  - Workdir/index setup:
    - `ovl_workdir_create()`, `ovl_make_workdir()`, `ovl_get_workdir()`
    - `ovl_get_indexdir()` verifies/stores root origin/upper file handles and cleans index contents.
  - Layer setup:
    - `ovl_get_upper()`, `ovl_get_layers()`, `ovl_get_lowerstack()`, `ovl_get_fsid()`, `ovl_get_data_fsid()`.
  - Safety/policy helpers:
    - `ovl_lower_dir()` gates features on file-handle support.
    - `ovl_check_overlapping_layers()` and trap setup prevent recursive/overlapping layer usage.
    - `ovl_init_uuid_xattr()` is invoked for persistent overlay fsid/uuid when applicable.
  - `ovl_fill_super_creds()` is the main mount constructor; `ovl_fill_super()` wraps it under creator creds.
- Dependencies:
  - Consumes `params.h` parsing state and almost all overlay helpers from `overlayfs.h`.
  - Uses VFS mount cloning, anon bdev allocation, export ops, xattr support checks, and fs_context APIs.
- Integration role:
  - Central mount-time orchestrator. It converts validated mount parameters into cloned layer mounts, feature flags, work/index dirs, the root overlay inode, and registered superblock ops.
- Risks:
  - Feature fallback is extensive; mount outcomes depend on underlying fs capabilities (xattrs, file handles, tmpfile, rename whiteout, d_type, UUID uniqueness).
  - Overlap/in-use detection is subtle and critical to prevent recursive corruption.
  - Volatile mount behavior depends on error-sequence sampling and persistent dirty markers.
- Study notes:
  - Follow `ovl_fill_super_creds()` top to bottom for mount flow.
  - Distinguish `workbasedir` from `workdir`; `indexdir` can replace `workdir`.
  - `ovl_get_root()` shows how root merge semantics and flags differ from ordinary lookup-created dentries.

## `sources/bpf-next/fs/overlayfs/util.c`
Purpose: shared overlayfs utilities for write accounting, path selection, dentry/inode flag handling, xattrs, metacopy/redirect/verity helpers, copy-up synchronization, index cleanup, and inode attribute copying.

- Important symbols:
  - Write/freeze helpers: `ovl_get_write_access()`, `ovl_want_write()`, `ovl_start_write()`, `ovl_drop_write()`.
  - Export/xino helpers: `ovl_can_decode_fh()`, `ovl_indexdir()`, `ovl_index_all()`, `ovl_verify_lower()`.
  - Stack helpers: `ovl_stack_alloc/cpy/put/free()`, `ovl_alloc_entry()`, `ovl_free_entry()`.
  - Path/dentry helpers: `ovl_path_type()`, `ovl_path_upper/lower/lowerdata/real/realdata()`, `ovl_dentry_upper/lower/lowerdata/real()`, `ovl_dentry_set_lowerdata()`.
  - Flag/state helpers: `ovl_set_upperdata()`, `ovl_has_upperdata()`, `ovl_dentry_set_opaque()`, `ovl_layer_set_xwhiteouts()`, `ovl_dentry_set_upper_alias()`.
  - Copy-up coordination: `ovl_already_copied_up()`, `ovl_copy_up_start()`, `ovl_copy_up_end()`.
  - Xattr/metadata helpers: `ovl_init_uuid_xattr()`, `ovl_get_dir_xattr_val()`, `ovl_xattr_table`, `ovl_check_setxattr()`, `ovl_set_impure()`, `ovl_check_protattr()`, `ovl_set_protattr()`.
  - Index/nlink helpers: `ovl_need_index()`, `ovl_nlink_start()`, `ovl_nlink_end()`, internal `ovl_cleanup_index()`.
  - Metacopy/redirect/verity helpers: `ovl_check_metacopy_xattr()`, `ovl_set_metacopy_xattr()`, `ovl_is_metacopy_dentry()`, `ovl_get_redirect_xattr()`, `ovl_validate_verity()`, `ovl_get_verity_digest()`.
  - `ovl_copyattr()` copies visible inode attributes from real upper/lower with idmap translation.
- Dependencies:
  - Bridges many callers in `namei.c`, `readdir.c`, `super.c`, xattr/copy-up code, and export paths.
  - Uses fs-verity, exportfs, xattrs, VFS permission/open paths, and mount idmaps.
- Integration role:
  - This is the subsystem utility layer. It codifies common semantics so lookup, readdir, copy-up, and mount code share the same interpretation of path type, upperdata, xattrs, and indexing.
- Risks:
  - Several helpers rely on memory barriers for lockless visibility (`ovl_dentry_set_lowerdata()`, `ovl_set_upperdata()`, `ovl_inode_update()`).
  - `ovl_get_redirect_xattr()` validates strict redirect formats; malformed xattrs become operational failures.
  - Copy-up and persistent nlink/index cleanup are highly stateful and easy to get wrong under races.
  - `ovl_copyattr()` directly mirrors real inode metadata, so callers must ensure correct realpath selection.
- Study notes:
  - This file explains many implicit invariants used elsewhere.
  - The `ovl_xattr_table` is the definitive mapping from logical overlay xattrs to trusted/user namespaces.
  - Understanding `ovl_path_type()` makes the rest of the subsystem much easier.

## `sources/bpf-next/fs/overlayfs/xattrs.c`
Purpose: overlayfs xattr mediation layer, including filtering private overlay xattrs, escaping user-visible names that collide with overlay’s namespace, and copy-up-on-write behavior for xattr mutation.

- Important symbols:
  - `ovl_is_escaped_xattr()`, `ovl_is_own_xattr()`, `ovl_is_private_xattr()` classify overlay-reserved names.
  - `ovl_xattr_set()` performs lower existence probing for removals, triggers copy-up when needed, then writes/removes xattrs on upper under overlay creds.
  - `ovl_xattr_get()` forwards reads to the current real path.
  - `ovl_listxattr()` filters private overlay xattrs and unescapes escaped overlay-prefixed user xattrs before exposing them.
  - `ovl_xattr_escape_name()` prepends `overlay.` after the trusted/user prefix so user xattrs colliding with overlay’s namespace can still be stored.
  - Handler tables:
    - `ovl_own_trusted_xattr_handler`
    - `ovl_own_user_xattr_handler`
    - `ovl_other_xattr_handler`
    - `ovl_xattr_handlers()` selects trusted vs user mode by mount option.
- Dependencies:
  - Uses overlay path/copy-up/write helpers from `overlayfs.h`.
  - Built on kernel xattr handler infrastructure and VFS xattr syscalls.
- Integration role:
  - Provides the superblock xattr handlers installed in `super.c`, shaping all userspace xattr operations on overlay dentries.
- Risks:
  - Namespace escaping is subtle; incorrect filtering would either leak internal metadata or hide legitimate user xattrs.
  - `ovl_xattr_set()` can trigger copy-up as a side effect of xattr mutation.
  - `ovl_listxattr()` does in-place buffer compaction and unescaping, so length bookkeeping matters.
- Study notes:
  - The escape scheme exists specifically so “user/trusted.overlay.*” names remain usable without colliding with overlay internal xattrs.
  - Reads go to the real path; writes always converge on upper after copy-up.

## `sources/bpf-next/fs/pidfs.c`
Purpose: implements `pidfs`, a pseudo-filesystem backing pidfds with inode/file semantics, exportable file handles, xattrs, poll/ioctl support, and deferred per-pid attribute lifetime management.

- Important symbols/configuration:
  - Root/global state: `pidfs_root_path`, `pidfs_mnt`, `pidfs_ino_ht`, `pidfs_attr_cachep`.
  - Inode numbering:
    - `pidfs_alloc_ino()` uses a 64-bit cookie on 64-bit systems or split ino/generation on 32-bit.
    - `pidfs_encode_fh()` exports the 64-bit pid inode identity as `FILEID_KERNFS`.
  - Per-pid state:
    - `struct pidfs_attr` contains xattrs and anonymous exit/coredump metadata.
    - `pidfs_register_pid()`, `pidfs_exit()`, `pidfs_coredump()`, `pidfs_free_pid()` manage lifecycle and published attributes.
  - File behavior:
    - `pidfd_poll()` signals task exit.
    - `pidfd_ioctl()` handles namespace-opening ioctls and extensible `PIDFD_GET_INFO`.
    - `pidfs_file_release()` implements `PIDFD_AUTOKILL`.
  - Export/stash path:
    - `pidfs_fh_to_dentry()` resolves file handles back to live pid dentries.
    - `pidfs_stash_dentry()` and `pidfs_stashed_ops` integrate with stashed-dentry infrastructure.
  - Xattr support:
    - trusted xattrs only, via `simple_xattrs`.
    - `pidfs_listxattr()`, `pidfs_xattr_get()`, `pidfs_xattr_set()`.
  - Filesystem registration:
    - `pidfs_init_fs_context()` uses `init_pseudo()`, sets export/dentry/xattr ops.
    - `pidfs_init()` initializes hash table, slab cache, and mounts the pseudo-fs.
- Dependencies:
  - Uses pid/task/ns/cgroup/core-dump internals, rhashtable, llist/workqueue cleanup, pseudo-fs helpers, simple_xattrs, exportfs, and pidfd UAPI constants.
- Integration role:
  - Replaces anonymous pidfd backing with a real pseudo-filesystem object model, enabling stable inode/file-handle identity, richer ioctls, xattrs, and namespace-aware export/open-by-handle behavior.
- Risks:
  - Concurrency around `pid->attr` is central: `pidfs_register_pid()`, `pidfs_exit()`, and readers use barriers/spinlocks to publish partial vs complete exit/coredump info safely.
  - Exported file handles only resolve live, non-exited tasks within the caller’s pid namespace hierarchy.
  - `PIDFD_AUTOKILL` in `release()` is intentionally forceful and currently excludes kthreads/user workers.
- Study notes:
  - Follow three lifetimes separately: `struct pid`, `pidfs_attr`, and stashed dentries/inodes.
  - `PIDFS_PID_DEAD` is the guard that prevents creating pidfs objects once exit bookkeeping can no longer be guaranteed.
  - `pidfd_info()` is the main extensible ABI surface; it carefully handles variable struct sizes and supported-mask reporting.
