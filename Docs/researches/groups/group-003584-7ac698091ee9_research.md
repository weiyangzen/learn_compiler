## `sources/bpf-next/fs/fhandle.c`
- Purpose: implements `name_to_handle_at()` and `open_by_handle_at()` plus helpers that translate VFS paths to exportfs file handles and back.
- Important symbols: `do_sys_name_to_handle()`, `handle_to_path()`, `do_handle_to_path()`, `may_decode_fh()`, `get_path_anchor()`, `vfs_dentry_acceptable()`, `file_open_handle()`. Flag plumbing centers on `AT_HANDLE_FID`, `AT_HANDLE_CONNECTABLE`, `AT_HANDLE_MNT_ID_UNIQUE`, `EXPORT_FH_*`, and user-visible `FILEID_*` bits.
- Dependencies/integration: tightly coupled to `exportfs` encode/decode callbacks, mount identity (`mnt_id` vs `mnt_id_unique`), namespace roots (`pidfs`, `nsfs`), capability checks, and filesystem-specific `s_export_op->permission/open`.
- Risks: many permission paths are capability- and namespace-sensitive; connectable handles require connected dentries and subtree accessibility; decode accepts only bounded handle sizes and strips user flags before filesystem decode; error mapping intentionally translates historical `FILEID_INVALID`/`-ENOSPC` behavior to `-EOVERFLOW`.
- Study notes: the decode path distinguishes “can mount filesystem” from “can bind-mount subtree” and uses `HANDLE_CHECK_SUBTREE`/`HANDLE_CHECK_PERMS` to approximate reachability without full rename exclusion.

## `sources/bpf-next/fs/file.c`
- Purpose: owns per-process file descriptor table lifecycle, allocation, duplication, close-range operations, and safe lookup/reference acquisition for `struct file *`.
- Important symbols: `alloc_fd()`, `expand_files()/expand_fdtable()`, `dup_fd()`, `fd_install()`, `file_close_fd_locked()`, `close_range`, `__fget_files_rcu()`, `fdget()/fdget_pos()`, `replace_fd()`, `receive_fd()`, `ksys_dup3()`. Refcount slowpath is `__file_ref_put()`.
- Dependencies/integration: relies on `files_struct`/`fdtable` bitmaps, RCU publication, `file_ref_*`, RLIMIT_NOFILE, `security_file_receive()`, `filp_close()`, and task file-table sharing semantics.
- Risks: heavy concurrency surface around resize vs install, close vs lookup, and dup-to-uninitialized-slot races; code explicitly returns `-EBUSY` for the “allocated but not yet installed” dup2/dup3 race instead of overwriting a reserved slot.
- Study notes: two-level bitmap (`open_fds` plus `full_fds_bits`) is the core scalability trick; `__fget_light()` avoids ref bumps when `files->count == 1`, while RCU-safe lookup paths defensively handle `SLAB_TYPESAFE_BY_RCU` reuse.

## `sources/bpf-next/fs/file_attr.c`
- Purpose: generic VFS layer for file attribute get/set operations, legacy ioctls (`FS_IOC_{GET,SET}FLAGS`, `FS_IOC_{FSGETXATTR,FSSETXATTR}`), and new `file_getattr`/`file_setattr` syscalls.
- Important symbols: `fileattr_fill_xflags()`, `fileattr_fill_flags()`, `vfs_fileattr_get()`, `vfs_fileattr_set()`, `fileattr_set_prepare()`, `copy_fsxattr_to_user()`, `file_attr_to_fileattr()`.
- Dependencies/integration: dispatches to inode ops `fileattr_get`/`fileattr_set`, LSM hooks, fscrypt policy checks, idmapped mounts, quota/project-id validation, fsnotify xattr notifications, and generic `copy_struct_{to,from}_user()` extensibility.
- Risks: semantic split between `flags` and `fsx_xflags` is subtle; namespace restrictions forbid project quota state changes outside `init_user_ns`; attribute validity depends on inode type (`REG`, `DIR`) and read-only xflag masking.
- Study notes: `vfs_fileattr_set()` first fetches current attributes to fill unspecified fields, then validates cross-field combinations under inode lock, making filesystem callbacks receive a normalized full state rather than only deltas.

## `sources/bpf-next/fs/file_table.c`
- Purpose: manages global `struct file` object allocation, accounting, cache setup, final release, and deferred `fput()` execution.
- Important symbols: `alloc_empty_file()`, `alloc_empty_file_noaccount()`, `alloc_empty_backing_file()`, `file_init_path()`, `alloc_file_pseudo*()`, `__fput()`, `fput()`, `fput_close()`, `flush_delayed_fput()`, `files_init()`, `files_maxfiles_init()`.
- Dependencies/integration: ties into security hooks, per-cpu global open-file accounting (`nr_files`), SLAB caches with `SLAB_TYPESAFE_BY_RCU`, fsnotify, eventpoll, cdev lifetime, credentials, task_work, and delayed work fallback.
- Risks: final cleanup ordering is strict; backing files carry extra user-path/security payload and must go through `backing_file_free()`; delayed `fput` is context-sensitive and kernel threads may need synchronous variants to avoid deadlocks/leaks.
- Study notes: `init_file()` intentionally initializes `f_ref` last because RCU lookups may see recycled objects; pseudo/backing/noaccount variants are for kernel-internal files that should not affect user-visible file-count limits.

## `sources/bpf-next/fs/filesystems.c`
- Purpose: maintains the global linked list of registered filesystem types, lookup/autoload helpers, proc/sysfs exposure, and registration/unregistration APIs.
- Important symbols: `register_filesystem()`, `unregister_filesystem()`, `get_fs_type()`, `__get_fs_type()`, `find_filesystem()`, optional `sysfs` syscall handlers, and `/proc/filesystems` show logic.
- Dependencies/integration: uses module refcounting (`try_module_get`, `module_put`), `request_module("fs-%s")`, fs parameter description validation, procfs/sysctl/sysfs conditionals, and RCU grace period after unregister.
- Risks: callers must respect module lifetime rules; names with subtype suffixes require `FS_HAS_SUBTYPE`; unregister waits for RCU readers after unlinking from the global list.
- Study notes: locking is classic rwlock over a simple list, with the design relying on either holding the list lock or holding a module reference before dereferencing a filesystem type.

## `sources/bpf-next/fs/freevxfs/Kconfig`
- Purpose: build-time configuration gate for the FreeVxFS driver.
- Important symbols/configuration: `CONFIG_VXFS_FS` is a `tristate`, depends on `BLOCK`, selects `BUFFER_HEAD`; help text states read-only support and tested VxFS versions 2/3/4.
- Dependencies/integration: module name is `freevxfs`; mount type exposed to userspace is `vxfs`, not `freevxfs`.
- Risks: help text explicitly warns about format differences across OS ports and limited support scope; no write support is advertised.
- Study notes: useful context for the source subset: the implementation should be read as a legacy, read-only block filesystem driver.

## `sources/bpf-next/fs/freevxfs/Makefile`
- Purpose: declares the object list composing the `freevxfs` module/built-in.
- Important symbols/configuration: `obj-$(CONFIG_VXFS_FS) += freevxfs.o`; `freevxfs-objs := vxfs_bmap.o vxfs_fshead.o vxfs_immed.o vxfs_inode.o vxfs_lookup.o vxfs_olt.o vxfs_subr.o vxfs_super.o`.
- Dependencies/integration: build is entirely within `fs/freevxfs/`; headers provide cross-file APIs and on-disk layout definitions.
- Risks: no optional feature split is present; all listed translation units are always built together when enabled.
- Study notes: the module surface is small and maps cleanly to mount/init, metadata discovery, inode decoding, directory traversal, and block mapping.

## `sources/bpf-next/fs/freevxfs/vxfs.h`
- Purpose: primary on-disk and in-core superblock/types header for the VxFS driver.
- Important symbols: `VXFS_SUPER_MAGIC`, `VXFS_ROOT_INO`, `struct vxfs_sb`, `struct vxfs_sb_info`, byte-order helpers `fs16_to_cpu()/fs32_to_cpu()/fs64_to_cpu()`, mode constants `VXFS_IF*`, org-type constants `VXFS_ORG_*`, and `VXFS_SBI()`.
- Dependencies/integration: all VxFS code depends on this for endian-safe decoding and type tests; `vxfs_sb_info` stores discovered metadata inodes and OLT/fshead locations.
- Risks: many disk fields are declared but only partially used; driver behavior depends on `byte_order` being established correctly during mount; internal-only VxFS inode types must not leak as normal VFS modes.
- Study notes: the mode/type scheme is VxFS-specific and separate from Unix `S_IF*`; conversion to Linux types happens later in inode instantiation.

## `sources/bpf-next/fs/freevxfs/vxfs_bmap.c`
- Purpose: translates VxFS logical file blocks to physical disk blocks for ext4-style and typed-extent inode organizations.
- Important symbols: `vxfs_bmap1()`, `vxfs_bmap_ext4()`, `vxfs_bmap_typed()`, recursive helper `vxfs_bmap_indir()`.
- Dependencies/integration: consumes `vxfs_inode_info` organization unions, superblock byte-order helpers, and buffer-cache reads via `sb_bread()`. `vxfs_subr.c` uses `vxfs_bmap1()` to implement `bread`/`getblk`.
- Risks: unsupported org types and unexpected typed records hit `BUG()` or warnings; `TYPED_DEV4` is detected but not supported; recursion depth in typed indirection is unbounded by this file; correctness depends on disk metadata sanity.
- Study notes: block mapping is read-only and defensive only to a point; zero return is the general “unmapped/error” signal, not a detailed errno.

## `sources/bpf-next/fs/freevxfs/vxfs_dir.h`
- Purpose: defines on-disk directory block and directory-entry layout plus size/alignment macros.
- Important symbols: `struct vxfs_dirblk`, `struct vxfs_direct`, `VXFS_NAMELEN`, `VXFS_DIRLEN()`, `VXFS_DIRBLKOV()`.
- Dependencies/integration: consumed by directory lookup/readdir logic in `vxfs_lookup.c`; endian conversion of header fields relies on `fs16_to_cpu()`.
- Risks: fixed-size `d_name[256]` and record-length traversal mean malformed records can destabilize iteration if upstream validation is weak.
- Study notes: the hash-chain fields exist but Linux driver comments say the hash is not used for acceleration here.

## `sources/bpf-next/fs/freevxfs/vxfs_extern.h`
- Purpose: central cross-file prototype header for the VxFS implementation.
- Important symbols: exported VxFS helpers and operation tables such as `vxfs_bmap1()`, `vxfs_read_fshead()`, `vxfs_iget()`, `vxfs_dir_operations`, `vxfs_read_olt()`, `vxfs_aops`, `vxfs_immed_aops`, `vxfs_bread()`.
- Dependencies/integration: ties the translation units together without exposing implementation details to the rest of VFS.
- Risks: none by itself; serves as the dependency map for the module.
- Study notes: useful index for navigating the module’s control flow from mount (`read_olt`, `read_fshead`) to inode/data operations.

## `sources/bpf-next/fs/freevxfs/vxfs_fshead.c`
- Purpose: reads the VxFS fileset header inode and extracts structural and primary fileset header records to locate inode-list metadata.
- Important symbols: `vxfs_getfsh()`, `vxfs_read_fshead()`.
- Dependencies/integration: uses `vxfs_blkiget()` for early inode access, `vxfs_bread()` for header blocks, `struct vxfs_fsh` layout from `vxfs_fshead.h`, and fills `vxfs_sb_info::{vsi_fship,vsi_stilist,vsi_ilist}`.
- Risks: heavily validation-driven; wrong inode types or missing headers abort mount with `-EINVAL`; cleanup paths are manual and important because several metadata inodes are allocated incrementally.
- Study notes: this is the second-stage metadata bootstrap after OLT parsing; it transitions from extent/inode-number discovery into live inode objects for the inode lists.

## `sources/bpf-next/fs/freevxfs/vxfs_fshead.h`
- Purpose: defines the on-disk VxFS fileset header record used during mount bootstrap.
- Important symbols: `struct vxfs_fsh` and its key fields `fsh_iauino`, `fsh_ilistino[]`, `fsh_lctino`, `fsh_maxinode`.
- Dependencies/integration: parsed by `vxfs_fshead.c`.
- Risks: comments explicitly note that only an initial subset is modeled because later fields vary by VxFS version/port.
- Study notes: the header is intentionally partial; consumers should not assume the C struct covers the entire on-disk record.

## `sources/bpf-next/fs/freevxfs/vxfs_immed.c`
- Purpose: implements pagecache reads for “immediate” VxFS files, where file contents are embedded directly in the inode.
- Important symbols: `vxfs_immed_read_folio()`, `vxfs_immed_aops`.
- Dependencies/integration: uses `vxfs_inode_info.vii_immed` and is selected by `vxfs_iget()` for immediate regular files/directories and some symlinks.
- Risks: assumes folio reads can memcpy directly from the in-inode data region; no bounds checks are visible here beyond higher-level inode sizing assumptions.
- Study notes: this is the key read-path distinction between inline-data objects and block-mapped objects.

## `sources/bpf-next/fs/freevxfs/vxfs_inode.c`
- Purpose: decodes on-disk VxFS inodes into VFS inodes, supports multiple lookup paths for metadata inodes, and finalizes per-type VFS operations.
- Important symbols: `vxfs_transmod()`, `dip2vip_cpy()`, `vxfs_blkiget()`, `__vxfs_iget()`, `vxfs_stiget()`, `vxfs_iget()`, `vxfs_evict_inode()`.
- Dependencies/integration: depends on superblock bootstrap state (`vsi_ilist`, `vsi_stilist`), pagecache or buffer-cache reads, directory ops from `vxfs_lookup.c`, read aops from `vxfs_subr.c`/`vxfs_immed.c`, and VFS helpers for symlinks/special files.
- Risks: read path is split between buffer-cache bootstrap and pagecache steady state; symlink handling differs for immediate vs non-immediate data; type/org mismatches would surface late via mode conversion or block mapping warnings.
- Study notes: `dip2vip_cpy()` is the core on-disk decode routine; it endian-swaps fixed fields but intentionally memcpy’s the organization union raw because its interpretation depends on `vii_orgtype`.

## `sources/bpf-next/fs/freevxfs/vxfs_inode.h`
- Purpose: defines on-disk and in-memory VxFS inode formats, extent formats, and helper macros for organization/type interpretation.
- Important symbols: `VXFS_ISIZE`, `VXFS_NDADDR`, `VXFS_NTYPED`, typed extent header masks/shifts, `struct vxfs_dinode`, `struct vxfs_inode_info`, `struct vxfs_ext4`, `struct vxfs_typed`, `VXFS_INO()`.
- Dependencies/integration: central ABI/header for inode decode, bmap logic, immediate-data reads, and mount-time metadata traversal.
- Risks: organization unions are layout-critical; incorrect endianness handling or misuse of `vdi_*` aliases would corrupt interpretation of the same bytes across file kinds.
- Study notes: `vxfs_inode_info` embeds `struct inode`, and the slab cache in `vxfs_super.c` usercopy-enables only the inline immediate-data region.

## `sources/bpf-next/fs/freevxfs/vxfs_lookup.c`
- Purpose: VxFS directory lookup and iteration implementation.
- Important symbols: `vxfs_lookup()`, `vxfs_readdir()`, `vxfs_find_entry()`, `vxfs_inode_by_name()`, `vxfs_dir_inode_ops`, `vxfs_dir_operations`.
- Dependencies/integration: relies on `vxfs_dir.h` record formats, page reads from `vxfs_get_page()`, inode instantiation via `vxfs_iget()`, and generic VFS directory emit helpers.
- Risks: directory parsing trusts on-disk `d_reclen` and block-header overhead; filename limit is enforced against `VXFS_NAMELEN`; file types emitted for entries are mostly `DT_UNKNOWN`, so type resolution is deferred to inode lookup.
- Study notes: `.` is synthesized, `..` comes from `vii_dotdot`, and directory contents are scanned linearly rather than via the on-disk hash chains.

## `sources/bpf-next/fs/freevxfs/vxfs_olt.c`
- Purpose: parses the Object Location Table (OLT) to discover core filesystem metadata locations needed for mount.
- Important symbols: `vxfs_read_olt()`, `vxfs_get_fshead()`, `vxfs_get_ilist()`, `vxfs_oblock()`.
- Dependencies/integration: uses `struct vxfs_olt*` layouts from `vxfs_olt.h`, fills `vxfs_sb_info::{vsi_fshino,vsi_iext}`, and is called early by `vxfs_fill_super()`.
- Risks: only single-extent OLTs are supported; bad magic or missing required OLT records abort mount; discovery is minimal and ignores other OLT entry types beyond what mount needs.
- Study notes: this is the first metadata bootstrap phase after locating the superblock and setting byte order.

## `sources/bpf-next/fs/freevxfs/vxfs_olt.h`
- Purpose: defines on-disk OLT header and record layouts plus type constants.
- Important symbols: `VXFS_OLT_MAGIC`, `VXFS_OLT_FSHEAD`, `VXFS_OLT_ILIST`, `struct vxfs_olt`, `struct vxfs_oltcommon`, `struct vxfs_oltfshead`, `struct vxfs_oltilist`.
- Dependencies/integration: parsed by `vxfs_olt.c`.
- Risks: comments imply version-/port-specific variance; only a subset of entry types is actively consumed by this driver.
- Study notes: the OLT is essentially the VxFS metadata directory for global objects.

## `sources/bpf-next/fs/freevxfs/vxfs_subr.c`
- Purpose: shared VxFS read-path helpers for page access, buffer reads, and address-space operations for block-mapped files.
- Important symbols: `vxfs_aops`, `vxfs_get_page()`, `vxfs_put_page()`, `vxfs_bread()`, internal `vxfs_getblk()`, `vxfs_read_folio()`, `vxfs_bmap()`.
- Dependencies/integration: `vxfs_bmap1()` supplies logical-to-physical mapping; VFS block helpers `block_read_full_folio()` and `generic_block_bmap()` handle generic pagecache IO.
- Risks: write/create path is nominally present in `vxfs_getblk()` signature but unsupported in practice; failures collapse to `-EIO` or null buffers without richer diagnosis.
- Study notes: this file is the bridge between VxFS’s custom extent logic and the kernel’s generic buffered-read infrastructure.

## `sources/bpf-next/fs/freevxfs/vxfs_super.c`
- Purpose: VxFS filesystem registration and mount/superblock lifecycle implementation.
- Important symbols: `vxfs_fill_super()`, `vxfs_try_sb_magic()`, `vxfs_put_super()`, `vxfs_statfs()`, `vxfs_reconfigure()`, inode slab alloc/free hooks, `vxfs_fs_type`, `vxfs_init()/vxfs_cleanup()`.
- Dependencies/integration: uses fs_context-based mount API, block-device superblock helpers, OLT/fshead bootstrap, root inode instantiation, and a dedicated inode slab cache with restricted usercopy window.
- Risks: mount supports only read-only mode and two hard-coded superblock locations/endian conventions; partial-failure cleanup is manual; unsupported version handling returns early.
- Study notes: the mount sequence is: allocate `vxfs_sb_info` -> probe superblock/byte order -> set final block size -> read OLT -> read fileset headers -> `vxfs_iget(VXFS_ROOT_INO)` -> `d_make_root()`.

## `sources/bpf-next/fs/fs-writeback.c`
- Purpose: core VFS writeback engine for dirty inodes/pages, flusher work scheduling, sync/writeback APIs, lazytime handling, and optional cgroup-writeback ownership switching.
- Important symbols: `struct wb_writeback_work`, `wb_queue_work()`, `wb_writeback()`, `writeback_sb_inodes()`, `__writeback_single_inode()`, `writeback_single_inode()`, `__mark_inode_dirty()`, `sync_inodes_sb()`, `wakeup_flusher_threads*()`, dirtytime delayed work, plus many `CONFIG_CGROUP_WRITEBACK` helpers such as `inode_switch_wbs()`.
- Dependencies/integration: deeply integrated with `bdi_writeback`, inode state bits (`I_DIRTY*`, `I_SYNC`, `I_WB_SWITCH`), address_space tags, block plugging, superblock sync locking, memcg CSS IDs, and tracepoints.
- Risks: highly concurrency-sensitive; correctness depends on paired barriers, list-lock/i_lock ordering, and careful handling of inodes moving between wb domains. Cgroup-writeback ownership switching is intentionally heuristic, not exact.
- Study notes: operationally there are three major flows: background/periodic flush scheduling, per-inode synchronous writeback APIs, and dirty-list bookkeeping when inodes are marked dirty or requeued after partial progress.

## `sources/bpf-next/fs/fs_context.c`
- Purpose: generic filesystem context allocation, parameter parsing, duplication, logging, cleanup, and transition-to-reconfigure support for the modern mount API.
- Important symbols: `vfs_parse_fs_param()`, `vfs_parse_fs_param_source()`, `generic_parse_monolithic()`, `alloc_fs_context()`, `fs_context_for_mount()/submount()/reconfigure()`, `vfs_dup_fs_context()`, `logfc()`, `put_fs_context()`, `vfs_clean_context()`, `finish_clean_context()`.
- Dependencies/integration: interfaces with filesystem `init_fs_context`/`parse_param`/`dup`/`free` ops, LSM parsing and security state, namespace inheritance, `get_filesystem()`, and mount reconfiguration paths.
- Risks: ownership transfer of `source`, `security`, and `root` is explicit and easy to misuse in filesystem code; parse ordering matters because generic sb flags and LSMs can consume parameters before filesystem-specific parsing.
- Study notes: unknown parameters fall through in a controlled order: common VFS flags -> LSM -> filesystem parser -> default `source` handling -> `invalf()`.

## `sources/bpf-next/fs/fs_dirent.c`
- Purpose: tiny helper module converting between on-disk filesystem file-type enums (`FT_*`), dirent dtypes (`DT_*`), and Unix mode-derived dtypes.
- Important symbols: `fs_ftype_to_dtype()`, `fs_umode_to_ftype()`, `fs_umode_to_dtype()`, lookup tables `fs_dtype_by_ftype[]` and `fs_ftype_by_dtype[]`.
- Dependencies/integration: exported GPL symbols for filesystem implementations that store compact file-type codes in directory entries.
- Risks: unsupported/out-of-range values degrade to `DT_UNKNOWN`/`FT_UNKNOWN`; conversion is intentionally lossy for unknown types.
- Study notes: this file is pure translation logic and has no state or locking concerns.
