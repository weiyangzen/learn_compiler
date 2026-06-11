## `sources/bpf-next/fs/hfsplus/wrapper.c`
- Purpose: mount-time discovery of an HFS+ volume header, including wrapped HFS metadata, partition offsets, and multisession CD session handling.
- Important symbols: `hfsplus_submit_bio()` aligns I/O to `hfsplus_min_io_size(sb)` and uses `bdev_rw_virt`; `hfsplus_read_mdb()` parses HFS wrapper metadata into `struct hfsplus_wd`; `hfsplus_get_last_session()` resolves CD session offsets; `hfsplus_read_wrapper()` is the main probe path.
- Dependencies: block layer (`bdev_rw_virt`, `bdev_nr_sectors`), CD-ROM helpers (`disk_to_cdi`, `cdrom_read_tocentry`, `cdrom_multisession`), HFS+ raw layout constants from `hfsplus_raw.h`, and partition fallback via `hfs_part_find()`.
- Integration role: initializes `hfsplus_sb_info` fields such as `min_io_size`, volume-header buffers, allocation block size, `blockoffset`, `part_start`, `sect_count`, and `fs_shift`, which the rest of HFS+ mount/runtime logic depends on.
- Risks/study notes: repeated `goto reread` path rewrites `part_start/part_size` based on wrapper or partition discovery; correctness depends on block-size power-of-two assumptions and valid secondary header match. Failure cleanup frees only allocated header buffers, so mount sequencing matters.

## `sources/bpf-next/fs/hfsplus/xattr.c`
- Purpose: core HFS+ extended-attribute implementation, including attribute-tree creation, set/get/list/remove operations, namespace handling, and special Finder Info / ACL flag treatment.
- Important symbols: `hfsplus_xattr_handlers[]` registers namespace handlers; `hfsplus_create_attributes_file()` lazily builds the on-disk attributes B-tree; `__hfsplus_setxattr()`, `__hfsplus_getxattr()`, `hfsplus_listxattr()`, and `hfsplus_removexattr()` implement the VFS-facing behavior; helper logic includes `is_known_namespace()`, `name_len()`, and `copy_name()`.
- Dependencies: HFS+ catalog and attr B-tree helpers (`hfs_find_init`, `hfsplus_find_cat`, `hfsplus_find_attr`, `hfsplus_create_attr`, `hfsplus_replace_attr`, `hfsplus_delete_attr`), inode dirtying helpers, Unicode conversion, Linux xattr namespace constants, and page cache primitives for writing attributes-file nodes.
- Integration role: bridges VFS xattr APIs to HFS+ storage rules. Finder Info is stored in catalog records, while normal xattrs go into the attributes file/B-tree; catalog flags `HFSPLUS_XATTR_EXISTS` and `HFSPLUS_ACL_EXISTS` keep higher-level metadata in sync.
- Risks/study notes: creation of the attributes file is serialized by `attr_tree_state`, but concurrent callers can still see `-EAGAIN`; only inline-data xattrs are supported on read, so fork/extents-based xattrs fail with `-EOPNOTSUPP`. Name assembly uses fixed-size buffers sized from `NLS_MAX_CHARSET_SIZE * HFSPLUS_ATTR_MAX_STRLEN`, so truncation assumptions should be checked alongside string conversion routines.

## `sources/bpf-next/fs/hfsplus/xattr.h`
- Purpose: public interface for HFS+ xattr support across namespace-specific implementation files.
- Important symbols: exported handler declarations (`hfsplus_xattr_*_handler`), handler table `hfsplus_xattr_handlers[]`, and core APIs `__hfsplus_setxattr`, `hfsplus_setxattr`, `__hfsplus_getxattr`, `hfsplus_getxattr`, `hfsplus_listxattr`, `hfsplus_init_security`.
- Dependencies: Linux `struct xattr_handler` and VFS inode/dentry types via `<linux/xattr.h>` and transitive filesystem headers.
- Integration role: central contract used by `xattr.c` plus namespace wrappers in `xattr_user.c`, `xattr_trusted.c`, and `xattr_security.c`.
- Risks/study notes: this header exposes both prefix-free internal helpers and prefix-appending wrappers; callers must choose the right layer to avoid double-prefixing names.

## `sources/bpf-next/fs/hfsplus/xattr_security.c`
- Purpose: `security.*` namespace adapter and inode-creation security label initialization for HFS+.
- Important symbols: `hfsplus_security_getxattr()`, `hfsplus_security_setxattr()`, `hfsplus_initxattrs()`, `hfsplus_init_security()`, and exported `hfsplus_xattr_security_handler`.
- Dependencies: Linux LSM/security API (`security_inode_init_security`), HFS+ generic xattr helpers, and `NLS_MAX_CHARSET_SIZE` sizing for temporary name buffers.
- Integration role: translates VFS/LSM security xattr requests into HFS+’s generic xattr storage, and applies initial security labels during inode creation.
- Risks/study notes: `hfsplus_initxattrs()` skips empty names and constructs full `"security." + name` strings manually with `strcpy`; correctness depends on upstream xattr names fitting the fixed max-length buffer.

## `sources/bpf-next/fs/hfsplus/xattr_trusted.c`
- Purpose: `trusted.*` namespace adapter for HFS+ xattrs.
- Important symbols: `hfsplus_trusted_getxattr()`, `hfsplus_trusted_setxattr()`, and `hfsplus_xattr_trusted_handler`.
- Dependencies: generic HFS+ xattr helpers from `xattr.c` and Linux trusted-prefix constants.
- Integration role: thin namespace shim plugged into `hfsplus_xattr_handlers[]`.
- Risks/study notes: access control for trusted attributes is not here; enforcement happens in generic listing logic (`capable(CAP_SYS_ADMIN)`) and normal VFS permission paths.

## `sources/bpf-next/fs/hfsplus/xattr_user.c`
- Purpose: `user.*` namespace adapter for HFS+ xattrs.
- Important symbols: `hfsplus_user_getxattr()`, `hfsplus_user_setxattr()`, and `hfsplus_xattr_user_handler`.
- Dependencies: generic HFS+ xattr helpers and Linux user-prefix constants.
- Integration role: exposes the standard user namespace through the shared HFS+ xattr engine.
- Risks/study notes: no additional validation is done here; namespace semantics and storage constraints come entirely from `xattr.c`.

## `sources/bpf-next/fs/hostfs/Makefile`
- Purpose: build rules for the UML `hostfs` filesystem.
- Important symbols/configuration: `hostfs-objs := hostfs_kern.o`; `hostfs-builtin-$(CONFIG_HOSTFS)` adds `hostfs_user.o` and `hostfs_user_exp.o`; `obj-$(CONFIG_HOSTFS) += hostfs.o`; includes `arch/um/scripts/Makefile.rules`.
- Dependencies: `CONFIG_HOSTFS` and UML-specific build rules.
- Integration role: splits kernel-side VFS code from user-side syscall wrappers and symbol exports, matching UML’s host/guest boundary.
- Risks/study notes: `hostfs_user.o` becomes builtin-only via `hostfs-builtin-*`, so linkage expectations differ from standard module layouts.

## `sources/bpf-next/fs/hostfs/hostfs.h`
- Purpose: ABI header shared between kernel-side `hostfs_kern.c` and user-side syscall wrapper code.
- Important symbols: `struct hostfs_timespec`, `struct hostfs_iattr`, `struct hostfs_stat`, and prototypes for all host-side file operations (`stat_file`, `open_file`, `set_attr`, `do_statfs`, etc.).
- Dependencies: UML OS glue (`<os.h>`), generated offsets, host uid/gid/loff_t types.
- Integration role: defines the marshaling format used to shuttle metadata and operations between VFS code and host libc/syscall wrappers.
- Risks/study notes: this is effectively a binary contract. Field sizes (`long long`, `unsigned int`) and flag expectations must remain synchronized across both compilation units.

## `sources/bpf-next/fs/hostfs/hostfs_kern.c`
- Purpose: main UML hostfs VFS implementation mapping Linux inode/file/superblock operations onto host filesystem calls.
- Important symbols: `struct hostfs_fs_info`, `struct hostfs_inode_info`, inode cache setup, path builders (`dentry_name`, `inode_name`), file ops (`hostfs_open`, `hostfs_readdir`, `hostfs_fsync`), aops (`hostfs_read_folio`, `hostfs_writepages`, `hostfs_write_begin/end`), inode ops (`hostfs_create`, `hostfs_lookup`, `hostfs_rename2`, `hostfs_setattr`), and fs-context parsing/mount setup.
- Dependencies: host-side helpers declared in `hostfs.h`, VFS helpers (`iget5_locked`, `generic_permission`, `get_tree_nodev`, `super_setup_bdi`), page cache/folio APIs, and UML boot-option parsing via `__uml_setup`.
- Integration role: presents a full filesystem type named `"hostfs"` for UML, with path confinement rooted at `root_ino` and optional append-only host opening mode.
- Risks/study notes: path synthesis prepends `host_root_path` onto raw dentry paths, so mount confinement depends on that string composition being correct. Open-state reuse (`fd` plus `mode`) is synchronized with `open_mutex` but still sensitive to host-side rename/unlink behavior outside the guest. `hostfs_show_options()` computes output relative to `root_ino`, so boot-time and mount-time roots interact.

## `sources/bpf-next/fs/hostfs/hostfs_user.c`
- Purpose: host-side syscall/libc wrapper layer implementing the operations declared in `hostfs.h`.
- Important symbols: `statx_to_hostfs()`, `stat_file()`, simple wrappers for access/open/read/write/fsync, metadata mutation in `set_attr()`, path operations (`make_symlink`, `rename2_file`, etc.), and `do_statfs()`.
- Dependencies: host libc/syscalls (`statx`, `pread64`, `pwrite64`, `futimes`, `statfs64`, `syscall(SYS_renameat2, ...)`), plus `os_makedev()` from UML OS support.
- Integration role: converts host kernel/userspace metadata into the compact `hostfs_*` structs consumed by the kernel half, and returns Linux-style negative errno values.
- Risks/study notes: `set_attr()` explicitly does not handle ctime. `rename2_file()` only supports architectures with hardcoded syscall numbers if libc lacks `SYS_renameat2`; unsupported platforms degrade to `-EINVAL`. `access_file()` overwrites, not accumulates, `mode` for read then ORs write/exec, which is fine but worth noticing.

## `sources/bpf-next/fs/hostfs/hostfs_user_exp.c`
- Purpose: exports hostfs user-wrapper symbols for GPL consumers.
- Important symbols: `EXPORT_SYMBOL_GPL(...)` lines for every wrapper in `hostfs_user.c`.
- Dependencies: module export infrastructure and declarations from `hostfs.h`.
- Integration role: makes the user-side helpers link-visible when `hostfs` is built in the UML environment that expects split objects.
- Risks/study notes: purely linkage plumbing; any prototype drift with `hostfs.h` or implementation drift with `hostfs_user.c` would surface at link/runtime boundaries.

## `sources/bpf-next/fs/hpfs/Kconfig`
- Purpose: configuration entry for HPFS filesystem support.
- Important symbols/configuration: `config HPFS_FS`, `depends on BLOCK`, `select BUFFER_HEAD`, `select FS_IOMAP`, module name `hpfs`.
- Dependencies: block device support plus buffer-head and iomap infrastructure.
- Integration role: enables the HPFS driver and declares its core kernel subsystem requirements.
- Risks/study notes: write support is advertised in help text; given the age and complexity of later code, this configuration is not just read-only plumbing.

## `sources/bpf-next/fs/hpfs/Makefile`
- Purpose: object list for the HPFS filesystem.
- Important symbols/configuration: `obj-$(CONFIG_HPFS_FS) += hpfs.o`; `hpfs-objs := alloc.o anode.o buffer.o dentry.o dir.o dnode.o ea.o file.o inode.o map.o name.o namei.o super.o`.
- Dependencies: `CONFIG_HPFS_FS`.
- Integration role: shows the subsystem split: allocation/maps, directory trees, EAs, file I/O, inode/superblock management.
- Risks/study notes: `super.o` is referenced but not present in this subset, so mount/error-policy details are intentionally out of scope here.

## `sources/bpf-next/fs/hpfs/alloc.c`
- Purpose: free-space bitmap management, sector/dnode allocation, freeing, and discard support for HPFS.
- Important symbols: allocation accounting helpers (`hpfs_claim_*`), `hpfs_chk_sectors()`, `hpfs_alloc_sector()`, `hpfs_alloc_if_possible()`, `hpfs_free_sectors()`, `hpfs_check_free_dnodes()`, `hpfs_alloc_dnode/fnode/anode()`, and `hpfs_trim_fs()`.
- Dependencies: bitmap mapping from `map.c`, four-sector buffer helpers, discard API `sb_issue_discard`, and superblock state in `hpfs_sb_info`.
- Integration role: underpins file growth, directory tree maintenance, EA storage, and online discard/trimming. Distinguishes general free-space bitmaps from the dedicated dirband bitmap.
- Risks/study notes: many paths assume 1-sector or 4-sector allocation units; dirband dnodes are special-cased. The code mutates cached free counts optimistically and poisons them to `-1` on underflow/overflow. Preallocation in `hpfs_alloc_sector()` can invalidate a successful primary allocation if follow-on reservation fails.

## `sources/bpf-next/fs/hpfs/anode.c`
- Purpose: manipulate HPFS allocation B+ trees for file data and EA storage, including lookup, extension, truncation, and teardown.
- Important symbols: `hpfs_bplus_lookup()`, `hpfs_add_sector_to_btree()`, `hpfs_remove_btree()`, `hpfs_ea_read/write/remove()`, `hpfs_truncate_btree()`, and `hpfs_remove_fnode()`.
- Dependencies: anode/fnode mapping from `map.c`, sector allocation/freeing from `alloc.c`, and on-disk B+ tree structures/macros from `hpfs.h`.
- Integration role: central extent-management layer used by regular file writes, truncation, EA large-value storage, and inode deletion.
- Risks/study notes: tree modification code is intricate and largely iterative to avoid recursion. It relies on `hpfs_stop_cycles()` when checks are enabled. Error handling during node splits allocates and frees multiple anodes/sectors, so partial-failure behavior deserves close review.

## `sources/bpf-next/fs/hpfs/buffer.c`
- Purpose: low-level sector and 4-sector mapping helpers, including hotfix remapping and readahead.
- Important symbols: `hpfs_search_hotfix_map*()`, `hpfs_prefetch_sectors()`, `hpfs_map_sector()`, `hpfs_get_sector()`, `hpfs_map_4sectors()`, `hpfs_get_4sectors()`, `hpfs_brelse4()`, `hpfs_mark_4buffers_dirty()`.
- Dependencies: buffer-head/block APIs (`sb_bread`, `sb_getblk`, `sb_breadahead`), allocation for bounce 2 KiB buffers when sectors are not contiguous in memory.
- Integration role: foundational I/O primitive for nearly all higher-level HPFS code; also hides bad-sector hotfix translations from callers.
- Risks/study notes: callers must hold the global HPFS lock. Four-sector helpers may return copied buffers rather than direct buffer-head memory; writers must call `hpfs_mark_4buffers_dirty()` before release or edits are lost.

## `sources/bpf-next/fs/hpfs/dentry.c`
- Purpose: HPFS dcache hashing and comparison with filesystem-specific case-folding and trailing-dot/space normalization.
- Important symbols: `hpfs_hash_dentry()`, `hpfs_compare_dentry()`, `hpfs_dentry_operations`.
- Dependencies: name helpers `hpfs_adjust_length`, `hpfs_upcase`, `hpfs_chk_name`, `hpfs_compare_names`.
- Integration role: ensures VFS dentry lookup semantics match HPFS filename rules rather than raw byte strings.
- Risks/study notes: special handling for `"."` and `".."` bypasses normal trimming. Invalid lookup names are rejected in compare, not only during create/lookup paths.

## `sources/bpf-next/fs/hpfs/dir.c`
- Purpose: directory file operations and lookup for HPFS.
- Important symbols: `hpfs_dir_release()`, `hpfs_dir_lseek()`, `hpfs_readdir()`, `hpfs_lookup()`, and exported `hpfs_dir_ops`.
- Dependencies: dnode traversal utilities (`map_pos_dirent`, `hpfs_de_as_down_as_possible`), inode initialization/read paths, name translation, and directory-position tracking helpers from `dnode.c`.
- Integration role: implements userspace-visible directory enumeration and path resolution, including special handling of synthetic `"."`/`"..”` entries encoded inside HPFS dnodes.
- Risks/study notes: directory positions use custom encoded offsets, with sentinel values `11`, `12`, `13`; several corruption checks convert issues into `-EFSERROR`/`-EIOERROR`. Lookup can initialize some regular-file inodes without reading full fnodes unless EAs force it.

## `sources/bpf-next/fs/hpfs/dnode.c`
- Purpose: manage HPFS directory B-tree nodes: inserting/removing dirents, splitting/merging dnodes, path-position maintenance, and traversal helpers.
- Important symbols: `hpfs_add_pos/del_pos()`, `hpfs_add_de()`, `hpfs_add_dirent()`, `hpfs_remove_dirent()`, `hpfs_count_dnodes()`, `hpfs_de_as_down_as_possible()`, `map_pos_dirent()`, `map_dirent()`, `hpfs_remove_dtree()`, `map_fnode_dirent()`.
- Dependencies: dnode/fnode mapping, dnode allocation/freeing, name comparison, and global inode-specific read-dir position bookkeeping stored in `hpfs_inode_info::i_rddir_off`.
- Integration role: this is the core directory mutation engine used by create, rename, unlink, rmdir, and readdir state repair.
- Risks/study notes: code maintains live `loff_t *` readers’ positions during structural modifications, which is unusual and fragile. Many balancing paths allocate memory mid-operation; comments explicitly note corruption risk if splitting cannot complete.

## `sources/bpf-next/fs/hpfs/ea.c`
- Purpose: read, write, create, and remove HPFS extended attributes stored inline in fnodes or externally in sectors/anodes.
- Important symbols: `hpfs_ea_ext_remove()`, `hpfs_read_ea()`, `hpfs_get_ea()`, `hpfs_set_ea()`, plus helpers for indirect EA values.
- Dependencies: EA sector/tree I/O from `anode.c`, sector allocation from `alloc.c`, and EA layout helpers from `hpfs_fn.h`.
- Integration role: supplies the metadata mechanism used elsewhere for UID/GID/MODE/DEV and symlink payloads.
- Risks/study notes: `hpfs_set_ea()` only updates existing attributes if the value size matches exactly; resizing is effectively unsupported. The comment explicitly says some paths are rarely used and not well trusted, especially migration from inline to external EA storage and anode-based EA expansion.

## `sources/bpf-next/fs/hpfs/file.c`
- Purpose: HPFS regular-file data path: block mapping, read/writeback, truncate, fsync, bmap, and fiemap.
- Important symbols: `hpfs_bmap()`, `hpfs_truncate()`, `hpfs_get_block()`, `hpfs_iomap_begin()`, `hpfs_read_folio()`, `hpfs_writepages()`, `hpfs_write_begin/end()`, `hpfs_fiemap()`, and exported `hpfs_aops`, `hpfs_file_ops`, `hpfs_file_iops`.
- Dependencies: allocation-tree lookup/update via `anode.c`, hotfix remapping via `buffer.c`, classic buffer-head helpers, and iomap/mpage infrastructure.
- Integration role: bridges HPFS’s extent trees to the Linux page cache and VFS file operations.
- Risks/study notes: writes only extend at exact EOF (`iblock<<9 == mmu_private`), and failures trigger manual rollback via `hpfs_write_failed()`. `hpfs_iomap_begin()` rejects write/zero iomap flags, so iomap use here is read/fiemap-oriented, not a full write conversion.

## `sources/bpf-next/fs/hpfs/hpfs.h`
- Purpose: on-disk HPFS format definitions and layout commentary.
- Important symbols: boot/super/spare block structs, code-page structures, directory-node and dirent layouts, allocation B+ tree structs (`bplus_header`, `fnode`, `anode`), and EA structures/flags.
- Dependencies: endian types and kernel helpers/macros such as `container_of`, `DECLARE_FLEX_ARRAY`, `static_assert`.
- Integration role: authoritative schema used by all HPFS implementation files to parse and mutate disk data.
- Risks/study notes: many bitfields are endian-dependent and guarded with `#ifdef __LITTLE_ENDIAN` / `__BIG_ENDIAN`. The comments make clear parts of the format are partially reverse-engineered; unsupported ACL/HPFS386 fields appear in structures but are not fully implemented.

## `sources/bpf-next/fs/hpfs/hpfs_fn.h`
- Purpose: shared internal API and inline helpers for HPFS implementation files.
- Important symbols: runtime state structs `hpfs_inode_info` and `hpfs_sb_info`, `quad_buffer_head`, dirent/EA helper inlines, allocation and map prototypes, locking helpers `hpfs_lock/unlock/assert`, and time conversion helpers.
- Dependencies: VFS, buffer-head, block, mutex, unaligned-access headers, plus `hpfs.h`.
- Integration role: central internal contract binding all HPFS source files together.
- Risks/study notes: HPFS uses a single filesystem-wide mutex for most VFS operations, prioritizing simplicity over concurrency. Several helper macros/inlines (`CHKCOND`, `tstbits`, `copy_de`) encode assumptions that higher-level code depends on heavily.

## `sources/bpf-next/fs/hpfs/inode.c`
- Purpose: inode initialization, disk-to-inode population, inode writeback, setattr handling, and eviction.
- Important symbols: `hpfs_init_inode()`, `hpfs_read_inode()`, `hpfs_write_inode_ea()`, `hpfs_write_inode()`, `hpfs_write_inode_nolock()`, `hpfs_setattr()`, `hpfs_write_if_changed()`, `hpfs_evict_inode()`.
- Dependencies: fnode/directory mapping, EA access helpers, file/directory ops exported from other HPFS units, and mount options stored in `hpfs_sb_info`.
- Integration role: translates HPFS fnode plus EA metadata into VFS inode state and pushes VFS state back into dirent/fnode fields.
- Risks/study notes: UID/GID/MODE and symlink data are encoded as EAs, not only as native inode fields. Writeback finds the parent directory inode and updates matching dirents, so parent linkage integrity is crucial. Root inode handling is special-cased repeatedly.

## `sources/bpf-next/fs/hpfs/map.c`
- Purpose: map on-disk HPFS metadata structures into memory with sanity checks.
- Important symbols: `hpfs_map_dnode_bitmap()`, `hpfs_map_bitmap()`, `hpfs_prefetch_bitmap()`, `hpfs_load_code_page()`, `hpfs_load_bitmap_directory()`, `hpfs_load_hotfix_map()`, `hpfs_map_fnode()`, `hpfs_map_anode()`, `hpfs_map_dnode()`, `hpfs_fnode_dno()`.
- Dependencies: low-level buffer helpers from `buffer.c`, on-disk structure definitions from `hpfs.h`, and mount state in `hpfs_sb_info`.
- Integration role: validation boundary between raw sectors and higher-level alloc/file/dir code.
- Risks/study notes: mapping helpers aggressively reject malformed magic values, node counts, offsets, and dirent packing. Because many callers treat `NULL` as hard corruption, these checks directly shape filesystem error behavior.

## `sources/bpf-next/fs/hpfs/name.c`
- Purpose: HPFS filename validation, normalization, case mapping, comparison, and long-name classification.
- Important symbols: `hpfs_chk_name()`, `hpfs_translate_name()`, `hpfs_compare_names()`, `hpfs_is_name_long()`, `hpfs_adjust_length()`, and `hpfs_upcase()`.
- Dependencies: code-page table loaded into `hpfs_sb_info::sb_cp_table`.
- Integration role: shared naming policy used by dcache ops, lookup, create, rename, and directory display.
- Risks/study notes: trailing dots/spaces are stripped to mimic OS/2 behavior. `hpfs_is_name_long()` contains DOS-compatibility heuristics and a suspicious `no_dos_char(name[i])` use inside the extension loop, worth revisiting when auditing name classification.

## `sources/bpf-next/fs/hpfs/namei.c`
- Purpose: namespace mutation operations for HPFS: create, mkdir, mknod, symlink, unlink, rmdir, rename, and symlink pagecache reads.
- Important symbols: `hpfs_update_directory_times()`, `hpfs_mkdir()`, `hpfs_create()`, `hpfs_mknod()`, `hpfs_symlink()`, `hpfs_unlink()`, `hpfs_rmdir()`, `hpfs_symlink_read_folio()`, `hpfs_rename()`, and exported `hpfs_dir_iops`, `hpfs_symlink_aops`.
- Dependencies: directory-tree mutation in `dnode.c`, fnode/dnode allocation, EA writing for symlinks and device metadata, and inode writeback helpers.
- Integration role: VFS mutation entrypoints that assemble new fnodes/dirents and keep parent directory metadata updated.
- Risks/study notes: many operations preallocate on-disk structures before inserting directory entries, then manually unwind on failure. Special files and symlinks require writable-EA support (`sb_eas >= 2`), so feature availability depends on mount configuration as well as code paths.
