## `sources/bpf-next/fs/f2fs/super.c`
Purpose: central F2FS mount/superblock implementation. It parses mount options, validates feature/config compatibility, mounts and remounts the filesystem, manages checkpoint/GC/discard/quota threads, reads and writes raw superblocks/checkpoints, exposes `super_operations`, and owns module init/exit registration.

Important symbols/configuration:
- `struct f2fs_fs_context`, `f2fs_param_specs[]`, `f2fs_parse_param()`: fs_context-based option parsing with `opt_mask`/`spec_mask` tracking for remount-safe application.
- `f2fs_check_opt_consistency()`, `f2fs_apply_options()`, `default_options()`: three-phase option handling; many paths are gated by `CONFIG_QUOTA`, `CONFIG_UNICODE`, `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_FS_ENCRYPTION`.
- `f2fs_fill_super()`, `__f2fs_remount()`, `kill_f2fs_super()`, `f2fs_put_super()`: mount, reconfigure, unmount lifecycle.
- `read_raw_super_block()`, `sanity_check_raw_super()`, `f2fs_sanity_check_ckpt()`, `f2fs_commit_super()`: on-disk validation and repair/rewrite of duplicated superblocks.
- `f2fs_sops`, `f2fs_fs_type`, `init_f2fs_fs()/exit_f2fs_fs()`: VFS integration and module-wide cache/subsystem registration.

Dependencies/integration role:
- Pulls in almost every core F2FS subsystem: node manager, segment manager, GC, xattrs, iostat, quota, fscrypt, fsverity, zoned block handling, sysfs/proc registration.
- `super.c` is the orchestration layer that wires feature helpers from the rest of `fs/f2fs/` into VFS mount/remount/shutdown flows.
- Exposes helpers consumed elsewhere, e.g. `max_file_blocks()` used by verity code.

Risks:
- Heavy state-machine complexity around remount rollback (`need_restart_*`, checkpoint toggling, RO/RW transitions).
- Many correctness paths depend on exact flag/lock ordering (`gc_lock`, `quota_sem`, `sb_lock`, `umount_mutex`, `SBI_*` flags).
- Feature/Kconfig combinations are subtle: zoned devices, casefold+unicode, quota feature vs journaled quota files, compression support, readonly images.
- Superblock “fixup” logic can mutate on-disk metadata during mount if alignment is off; recovery behavior differs for RO vs RW media.

Study notes:
- Trace mount flow: `f2fs_init_fs_context()` -> `f2fs_parse_param()` -> `f2fs_get_tree()` -> `f2fs_fill_super()`.
- For remount behavior, focus on `__f2fs_remount()` plus `f2fs_check_opt_consistency()` and rollback labels.
- For failure semantics, inspect `f2fs_handle_error()`, `f2fs_handle_critical_error()`, and checkpoint enable/disable paths.

## `sources/bpf-next/fs/f2fs/sysfs.c`
Purpose: defines F2FS runtime observability and tuning interfaces under sysfs and procfs. It maps in-memory fields and computed stats to per-mount kobjects and creates debug-style proc views for segment/discard/donation state.

Important symbols/configuration:
- `struct f2fs_attr` and `struct f2fs_base_attr`: generic attribute descriptors with custom show/store callbacks plus offset-based field access.
- `__struct_ptr()`, `f2fs_sbi_show()`, `__sbi_store()`: central dispatch for reading/writing fields across `f2fs_sb_info`, GC thread, segment manager, discard control, NM, ATGC, checkpoint control, and fault injection state.
- Attribute macros (`F2FS_RW_ATTR`, `F2FS_GENERAL_RO_ATTR`, etc.) generate the large sysfs surface.
- Kconfig-gated surfaces: `CONFIG_F2FS_STAT_FS`, `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_IOSTAT`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_FS_ENCRYPTION`.
- `f2fs_register_sysfs()/f2fs_unregister_sysfs()` and `f2fs_init_sysfs()/f2fs_exit_sysfs()` create global `/sys/fs/f2fs/{features,tuning}` plus per-superblock sysfs/proc trees.

Dependencies/integration role:
- Reads and mutates live state owned by `super.c`, segment manager, GC, discard, checkpoint, iostat, and fault injection code.
- Depends on `f2fs_commit_super()` for persistent updates to extension lists.
- Proc views (`segment_info`, `victim_bits`, `disk_map`, `inject_stats`, etc.) are inspection tools for operators and developers.

Risks:
- Store paths are mostly string-name special cases; adding new attributes without consistent validation/locking is easy to get wrong.
- Some writes affect live background threads and scheduling (`gc_urgent`, checkpoint ioprio, task nice values), so races and policy regressions matter.
- Offset-based generic access is compact but type-fragile; wrong `size` or `offset` would silently corrupt runtime state.
- Sysfs ABI is broad and partially deprecated (`features` vs `feature_list`); compatibility expectations matter.

Study notes:
- Read `__sbi_store()` first; it contains most policy/validation logic.
- Separate the four exposed surfaces: per-mount attributes, global kernel-supported features, per-mount on-disk feature list, and procfs debug dumps.
- The file is primarily control-plane glue, not core filesystem logic.

## `sources/bpf-next/fs/f2fs/verity.c`
Purpose: implements `fsverity_operations` for F2FS. Verity metadata is stored past EOF, aligned to the next 64 KiB boundary, while an xattr stores only the descriptor’s location/size.

Important symbols/configuration:
- `f2fs_verity_metadata_pos()`: layout rule for Merkle tree + descriptor placement.
- `pagecache_read()` / `pagecache_write()`: internal I/O helpers that can access pages beyond `i_size`, unlike normal VFS read/write paths.
- `struct fsverity_descriptor_location`: xattr payload format containing version, descriptor size, and file offset; this is ABI-relevant on-disk metadata.
- `f2fs_begin_enable_verity()` / `f2fs_end_enable_verity()`: setup, persist, and cleanup flow for `FS_IOC_ENABLE_VERITY`.
- `f2fs_get_verity_descriptor()`, `f2fs_read_merkle_tree_page()`, `f2fs_write_merkle_tree_block()`, and `f2fs_verityops`: integration points for generic fs-verity code.

Dependencies/integration role:
- Depends on xattr support (`f2fs_getxattr()`, `f2fs_setxattr()`), inode flags, quota initialization, inline-data conversion, truncate helpers, and `max_file_blocks()` from `super.c`.
- Chosen layout avoids xattr-size and encryption limitations: verity metadata must be encrypted with the file, but xattrs are not.

Risks:
- Crash consistency is delicate: metadata pages must be written before persisting the verity xattr/flag.
- Cleanup on failure truncates beyond-EOF metadata under `i_gc_rwsem[WRITE]`; missing that lock would race GC.
- Descriptor location validation is critical; bad xattr data is treated as corruption and reported via `f2fs_handle_error()`.

Study notes:
- The key design decision is “descriptor pointer in xattr, descriptor content in file data”.
- Compare `begin_enable`/`end_enable` with ext4’s verity flow; the file comments explain the divergence.

## `sources/bpf-next/fs/f2fs/xattr.c`
Purpose: implements F2FS extended attribute handlers and storage. Xattrs can live partly inline in the inode and partly in a dedicated xattr node block; this file handles lookup, list, read, write, initialization, and recovery.

Important symbols/configuration:
- Handler frontends: `f2fs_xattr_user_handler`, `trusted`, `security`, and `advise`, plus `f2fs_xattr_handlers[]`.
- Storage helpers: `read_inline_xattr()`, `read_xattr_block()`, `read_all_xattrs()`, `write_all_xattrs()`, `lookup_all_xattrs()`.
- Search/walk logic: `__find_xattr()`, `__find_inline_xattr()`, `list_for_each_xattr`.
- Mutation path: `__f2fs_setxattr()` and `f2fs_setxattr()`; protected by `i_xattr_sem` and wrapped in `f2fs_lock_op()`.
- Cache: `inline_xattr_slab`, `f2fs_init_xattr_cache()`, `f2fs_destroy_xattr_cache()`.

Dependencies/integration role:
- Integrates with VFS xattr handlers, security hooks, POSIX ACL plumbing, quota init, inode dirtying, fsync/checkpoint policy, and F2FS node allocation/truncation.
- Verity and fscrypt rely on this file for `F2FS_XATTR_INDEX_VERITY` and `F2FS_XATTR_INDEX_ENCRYPTION` storage.

Risks:
- Xattr walking is boundary-sensitive; corruption checks are explicit and set `SBI_NEED_FSCK` plus `ERROR_CORRUPTED_XATTR`.
- Updates may allocate or remove an xattr node block, so NID allocation/failure paths matter.
- `__f2fs_setxattr()` has a recovery retry path (`f2fs_recover_xattr_data()`) when metadata is inconsistent; that is a notable resilience mechanism.
- Directory xattr updates affect checkpoint behavior (`SBI_NEED_CP` vs `XATTR_DIR_INO`) depending on fsync mode.

Study notes:
- Understand the combined layout: inline region first, optional external xattr block second, then a terminating zero entry.
- The “advise” xattr is special: it is really a mutable inode policy byte, not generic stored name/value data.

## `sources/bpf-next/fs/f2fs/xattr.h`
Purpose: defines the on-disk/in-memory xattr format, size/alignment macros, name indexes, and exported interfaces for F2FS xattr support.

Important symbols/configuration:
- On-disk constants: `F2FS_XATTR_MAGIC`, `F2FS_XATTR_INDEX_*`, `F2FS_XATTR_NAME_ENCRYPTION_CONTEXT`, `F2FS_XATTR_NAME_VERITY`.
- Layout structs: `struct f2fs_xattr_header`, `struct f2fs_xattr_entry`.
- ABI/layout macros: `XATTR_ALIGN`, `ENTRY_SIZE`, `XATTR_NEXT_ENTRY`, `IS_XATTR_LAST_ENTRY`, `VALID_XATTR_BLOCK_SIZE`, `MIN_OFFSET`, `MAX_VALUE_LEN`.
- Inline-xattr sizing: `MIN_INLINE_XATTR_SIZE`, `MAX_INLINE_XATTR_SIZE`, `DEFAULT_XATTR_SLAB_SIZE`.
- Config stubs: under `#ifdef CONFIG_F2FS_FS_XATTR`, real declarations; otherwise inline `-EOPNOTSUPP` fallbacks.

Dependencies/integration role:
- Shared contract for `xattr.c`, verity, encryption, ACL, and any code that needs to reason about xattr packing or reserved indexes.
- The macros encode the effective on-disk ABI for xattr parsing and must stay consistent with existing images.

Risks:
- Size/alignment macros are security-sensitive; mistakes here would corrupt attribute traversal.
- Index values are compatibility-sensitive, especially encryption and verity indexes.

Study notes:
- The block diagram at the bottom is the fastest way to understand F2FS xattr packing.
- `MIN_OFFSET()` and `MAX_VALUE_LEN()` are the key capacity formulas used by the writer.

## `sources/bpf-next/fs/fat/Kconfig`
Purpose: Kconfig surface for the FAT family. It defines the base FAT library option, the `msdos` and `vfat` filesystem frontends, defaults for codepage/charset behavior, and a KUnit test option.

Important symbols/configuration:
- `config FAT_FS`: tristate core support selected by consumers; selects `BUFFER_HEAD`, `NLS`, `LEGACY_DIRECT_IO`.
- `config MSDOS_FS` and `config VFAT_FS`: user-visible frontends that `select FAT_FS`.
- `config FAT_DEFAULT_CODEPAGE`, `FAT_DEFAULT_IOCHARSET`, `FAT_DEFAULT_UTF8`: default mount-time encoding policy.
- `config FAT_KUNIT_TEST`: test build gated by `KUNIT && FAT_FS`.

Dependencies/integration role:
- Controls which objects in `fs/fat/Makefile` build and whether charset-related runtime defaults exist.
- `VFAT_FS` additionally gates the default IO charset and UTF-8 behavior.

Risks:
- Help text notes an important build constraint: if `FAT_FS` is a module, dependent FAT-based filesystems must also be modules.
- Default charset/codepage values affect filename interoperability and user-visible behavior.

Study notes:
- This file is policy/config only; implementation lives in the FAT object lists and frontend-specific namei files.
- `FAT_DEFAULT_UTF8` is explicitly discouraged as a blanket default in the help text.

## `sources/bpf-next/fs/fat/Makefile`
Purpose: build rules for FAT-family filesystem objects.

Important symbols/configuration:
- `obj-$(CONFIG_FAT_FS) += fat.o`
- `obj-$(CONFIG_VFAT_FS) += vfat.o`
- `obj-$(CONFIG_MSDOS_FS) += msdos.o`
- `fat-y := cache.o dir.o fatent.o file.o inode.o misc.o nfs.o`
- Frontend-specific objects: `vfat-y := namei_vfat.o`, `msdos-y := namei_msdos.o`
- Test target: `obj-$(CONFIG_FAT_KUNIT_TEST) += fat_test.o`

Dependencies/integration role:
- Encodes the split between the shared FAT core (`fat.o`) and the two naming/semantics frontends (`vfat.o`, `msdos.o`).
- Mirrors the Kconfig structure exactly: enabling a frontend links the common FAT core plus its own namei implementation.

Risks:
- Build composition is simple, but it implies interface boundaries: shared logic is in `fat-y`, while filename semantics differ in the frontend-specific objects.
- `fat_test.o` is independently gated, so tests can build alongside normal objects without altering production link composition.

Study notes:
- This is a concise map of the FAT codebase shape: common cache/dir/FAT-entry/inode/NFS logic in the core, frontend differences isolated to `namei_*`.
