## `sources/bpf-next/fs/ubifs/ubifs-media.h`
- Defines the UBIFS on-flash ABI: node magic/versioning, area layout, key formats, node type enums, and every packed node structure written to flash.
- Important constants are format gates (`UBIFS_FORMAT_VERSION`, `UBIFS_RO_COMPAT_VERSION`), geometry minima (`UBIFS_MIN_LEB_SZ`, `UBIFS_MIN_LEB_CNT`), key/node sizing (`UBIFS_MAX_KEY_LEN`, `UBIFS_*_NODE_SZ`), and feature flags for compression, encryption, authentication, and superblock/master semantics.
- `enum` value coupling matters: key types and node types for inode/data/dent/xent must stay aligned, and node type values are used as array indexes, so contiguity is part of the ABI.
- Integration role: this header is the serialization contract consumed by UBIFS I/O, journal, replay, index, LPT, authentication, and mount-time validation code.
- Main risks are ABI fragility and padding discipline. Several structs explicitly warn that changing padding requires updating helper zeroing functions elsewhere; all structs are `__packed` and little-endian, so consumers must not rely on native alignment.
- Study notes: focus on `struct ubifs_ch`, `ubifs_ino_node`, `ubifs_sb_node`, `ubifs_mst_node`, `ubifs_idx_node`, and how authentication extends branch/node payloads without changing fixed struct members.

## `sources/bpf-next/fs/ubifs/ubifs.h`
- Central internal UBIFS header: pulls in kernel dependencies, exposes all cross-module prototypes, and defines the in-memory state for inode, journal, TNC, LPT, budgeting, GC, replay, authentication, and mount options.
- Key symbols are `struct ubifs_info` as the per-superblock state hub, `struct ubifs_inode` as the in-memory inode wrapper, and the TNC/LPT types (`ubifs_znode`, `ubifs_zbranch`, `ubifs_lprops`, `ubifs_cnode` family).
- Configuration gates materially change behavior: `CONFIG_FS_ENCRYPTION`, `CONFIG_UBIFS_FS_AUTHENTICATION`, `CONFIG_UBIFS_FS_XATTR`, and `CONFIG_UBIFS_FS_SECURITY` toggle fields, helper behavior, and exported ops.
- Integration role: every UBIFS `.c` file depends on this header for shared locking rules, state ownership, helper wrappers, and subsystem entry points.
- Main risk is concurrency complexity. The comments document many lock and ordering requirements (`ui_mutex`, `xattr_sem`, `tnc_mutex`, `lp_mutex`, `commit_sem`, `buds_lock`, `log_mutex`); violating them would break consistency rather than type-checking.
- Study notes: the authentication helpers are intentionally no-ops when auth is disabled, so call sites should use the wrappers, not raw crypto APIs. The long comment on `struct ubifs_info` is effectively the subsystem map.

## `sources/bpf-next/fs/ubifs/xattr.c`
- Implements UBIFS extended attributes by storing each xattr value in a dedicated inode and each xattr name in an xentry node, reusing directory/TNC/journal machinery.
- Important functions are `create_xattr()`, `change_xattr()`, `ubifs_xattr_set()`, `ubifs_xattr_get()`, `ubifs_listxattr()`, `remove_xattr()`, `ubifs_purge_xattrs()`, and the VFS-facing `xattr_get` / `xattr_set` handlers.
- Dependencies are explicit: budgeting (`ubifs_budget_space`), inode creation (`ubifs_new_inode`), TNC lookups/iteration, journal update helpers, fscrypt names, and optional LSM hooks under `CONFIG_UBIFS_FS_SECURITY`.
- Integration role: exports `ubifs_xattr_handlers[]`, `ubifs_listxattr()`, `ubifs_purge_xattrs()`, and security-init support used during inode creation and VFS xattr operations.
- Risks visible here: `create_xattr()` clears `UBIFS_CRYPT_FL` unconditionally on its failure rollback path, which can clobber an existing encryption flag unrelated to the failing xattr; `ubifs_listxattr()` sizes by total stored names but filters some names from output, so the reported required length may overestimate visible output.
- Study notes: xattrs are synchronous, capped at `UBIFS_MAX_INO_DATA`, and accounted against both flash budget and `host_ui->{xattr_cnt,xattr_size,xattr_names}`. Locking is split between `xattr_sem` for xattr namespace ops and `ui_mutex` for host inode metadata updates.

## `sources/bpf-next/fs/udf/Kconfig`
- Declares the `UDF_FS` build option as a tristate for the UDF filesystem.
- Build-time dependencies are encoded via `select BUFFER_HEAD`, `CRC_ITU_T`, `NLS`, and `LEGACY_DIRECT_IO`; those choices match the implementation’s use of buffer heads, CRC validation, charset handling, and direct I/O paths.
- Integration role: this is the top-level configuration switch that controls whether the UDF objects in the Makefile are built and linked.
- Risk/study note: there are no tunables here beyond enable/module/disable; runtime behavior comes from mount flags and code paths, not Kconfig parameters.

## `sources/bpf-next/fs/udf/Makefile`
- Defines the UDF object aggregation: `obj-$(CONFIG_UDF_FS) += udf.o`.
- `udf-objs` lists the module composition and is the simplest map of implementation split: allocation, inode/superblock, directory/namei, partitioning, truncation, symlink, misc, time, and Unicode helpers.
- Integration role: ties the Kconfig symbol to the linked object set.
- Study note: the files in this work item are only a subset of the final linked module; unresolved helpers referenced in these sources are expected to live in the other listed objects.

## `sources/bpf-next/fs/udf/balloc.c`
- Implements UDF block allocation and freeing for both supported free-space representations: bitmap-backed and unallocated-space-table-backed partitions.
- Important public entry points are `udf_free_blocks()`, `udf_prealloc_blocks()`, and `udf_new_block()`. Internal backends are split into `udf_bitmap_*` and `udf_table_*` families, with `load_block_bitmap()` / `read_block_bitmap()` handling cached bitmap validation.
- Dependencies include `udf_sb_info` partition metadata, `udf_inode_info`, bitops, overflow checking, extent walkers (`udf_next_aext`, `udf_write_aext`, `__udf_add_aext`), and logical-volume integrity updates via `udf_add_free_space()`.
- Integration role: this is the allocator used by inode creation, extent growth, preallocation, and truncate/free paths elsewhere in UDF.
- Risks: bitmap free path logs double-free-ish conditions (`udf_set_bit()` already set) but still updates free-space accounting; table-free logic is complex and mutates extent descriptors while holding `s_alloc_mutex`, so corruption handling is delicate.
- Study notes: in the bitmap backend, “free” bits are set and allocation clears them. The table backend edits unallocated extents directly, including stealing a block to create an indirect extent when descriptor space runs out.

## `sources/bpf-next/fs/udf/dir.c`
- Provides VFS directory file operations and readdir behavior on top of the lower-level file-identifier iterator.
- Key functions are `udf_readdir()`, `udf_dir_open()`, `udf_dir_release()`, and `udf_dir_llseek()`. Exported integration surface is `udf_dir_operations`.
- Dependencies are the iterator API from `directory.c`, inode i_version tracking, UDF mount flags (`UDF_FLAG_UNDELETE`, `UDF_FLAG_UNHIDE`), filename decoding, and generic VFS directory helpers.
- Integration role: used by `inode.c` when a UDF file entry is recognized as a directory.
- Risks: if the directory changes or userspace seeks arbitrarily, `udf_readdir()` may rescan from the start to validate position because UDF has no robust self-identifying dirent boundary marker; type emission is always `DT_UNKNOWN`.
- Study notes: `ctx->pos` is not a raw byte offset. The code stores `((iter.pos >> 2) + 1)`, preserving 4-byte alignment semantics while reserving `0` for `"."`.

## `sources/bpf-next/fs/udf/directory.c`
- Implements low-level directory entry parsing, verification, iteration, rewriting, and block-extension helpers around `struct fileIdentDesc`.
- Important pieces are `udf_verify_fi()`, `udf_fiiter_init()`, `udf_fiiter_advance()`, `udf_fiiter_release()`, `udf_fiiter_write_fi()`, `udf_fiiter_update_elen()`, `udf_fiiter_append_blk()`, and the AD access helpers `udf_get_fileshortad()` / `udf_get_filelongad()`.
- Dependencies include ECMA-167 descriptor layouts, CRC-ITU-T, extent mapping (`inode_bmap`, `udf_next_aext`, `udf_write_aext`), metadata-buffer tracking, and block readahead.
- Integration role: this is the shared directory walker/editor used by readdir and by metadata operations that need to inspect or rewrite file identifier descriptors.
- Risks: iterator init uses `kmalloc(... | __GFP_NOFAIL)` on the assumption that verified-directory operations must not fail mid-update; corruption checks are strict and return `-EFSCORRUPTED` for oversize entries, bad CRC lengths, misaligned `impUse`, and extent holes.
- Study notes: the iterator supports both AD-in-ICB directories and block-backed directories. It can span two buffer_heads because a file identifier or its name can cross a block boundary, and writeback recomputes descriptor CRC/tag checksum after edits.

## `sources/bpf-next/fs/udf/ecma_167.h`
- Raw spec header for ECMA-167/UDF on-media structures, constants, and bitfields.
- Important ABI structures include `tag`, `lb_addr`, `short_ad`, `long_ad`, `ext_ad`, `fileEntry`, `extendedFileEntry`, `fileIdentDesc`, `spaceBitmapDesc`, `logicalVolIntegrityDesc`, and the volume/partition descriptors.
- Dependencies are minimal (`linux/types.h`), which is appropriate because this is a binary-layout header rather than behavioral code.
- Integration role: every parser/writer in UDF depends on these packed definitions to interpret disc metadata and allocation descriptors.
- Risks: consumers must honor little-endian fields, packed layout, flexible-array tails, and encoded length/type fields (`EXT_LENGTH_MASK`, `EXT_TYPE_MASK`). Mis-sized or unchecked accesses would become on-disk corruption bugs.
- Study notes: extent types live in the top two bits of extent lengths; descriptor tags carry both checksum and CRC; `ICBTAG_FLAG_AD_*` selects the allocation descriptor format used by inode/extents.

## `sources/bpf-next/fs/udf/file.c`
- Implements regular-file VFS operations, mmap write-fault handling, ioctl support, fsync, and setattr for UDF.
- Important functions are `udf_page_mkwrite()`, `udf_file_write_iter()`, `udf_ioctl()`, `udf_release_file()`, `udf_file_mmap()`, `udf_fsync()`, and `udf_setattr()`. Exported ops are `udf_file_operations` and `udf_file_inode_operations`.
- Dependencies are generic file/block helpers, UDF block mapping and inline-file conversion (`udf_expand_file_adinicb`), truncate/grow support (`udf_setsize`), metadata-buffer sync, and capability checks for privileged ioctls.
- Integration role: this is the VFS bridge for regular files after `inode.c` classifies a file entry as regular.
- Risks: inline AD-in-ICB files require special handling across mmap, write, and truncate paths; missing a special case would corrupt inline data. `UDF_RELOCATE_BLOCKS` is privileged but directly exposes relocation behavior to userspace.
- Study notes: mapped writes allocate blocks in `page_mkwrite`, not during writeback; inline files update `i_lenAlloc` after successful writes; `release` discards preallocation and trims tail extents when the last writer closes.

## `sources/bpf-next/fs/udf/ialloc.c`
- Handles inode allocation and freeing at the UDF level.
- `udf_new_inode()` allocates a fresh VFS inode, chooses FE vs EFE backing, allocates the on-disk block via `udf_new_block()`, initializes UDF-private fields, picks AD format from mount flags, and inserts the inode into the inode cache. `udf_free_inode()` releases the single FE/EFE block.
- Dependencies are allocator entry points, superblock flags (`UDF_FLAG_USE_EXTENDED_FE`, `UDF_FLAG_USE_AD_IN_ICB`, `UDF_FLAG_USE_SHORT_AD`), logical-volume unique IDs, and standard inode ownership/timestamp helpers.
- Integration role: used by create/mkdir/symlink and other object-creation paths elsewhere in UDF.
- Risks: if allocation succeeds but later insertion fails, cleanup relies on bad-inode/iput eviction flow rather than explicit rollback in this function; inode numbering is derived from mapped block location, so allocator correctness feeds identity.
- Study notes: directory location is used as the initial allocation goal, and `i_data` sizing differs between FE and EFE because the descriptor headers have different sizes.

## `sources/bpf-next/fs/udf/inode.c`
- Core UDF inode implementation: reads/writes FE/EFE metadata, manages extent trees and caches, supplies address-space ops, handles inline-file (`AD_IN_ICB`) behavior, and implements block mapping, truncate, and file growth.
- Major symbols are `udf_aops`, `__udf_iget()`, `udf_read_inode()`, `udf_update_inode()`, `udf_get_block()`, `inode_bmap()`, `udf_extend_file()`, `udf_expand_file_adinicb()`, and the extent-manipulation helpers (`udf_next_aext`, `udf_write_aext`, `udf_add_aext`, `udf_delete_aext`, `udf_insert_aext`).
- Dependencies are broad: ECMA-167 structs, metadata-buffer management, block I/O helpers, the allocator from `balloc.c`, directory helpers, CRC/tag update helpers, and VFS page-cache / mpage infrastructure.
- Integration role: this file is the storage engine for nearly all higher-level UDF operations. Directory, regular-file, truncate, sync, and mount/iget paths all depend on it.
- Risks: this is the highest-complexity file in the set. Extent mutation is stateful and partially manual; the code explicitly notes that failed insertions can leak blocks or corrupt extent lists. Corrupt-media containment relies on caps like `UDF_MAX_ICB_NESTING` and `UDF_MAX_INDIR_EXTS`.
- Study notes: `AD_IN_ICB` is a separate storage mode with dedicated read/write/readahead/writeback paths. The extent cache stores a `bh`-backed `extent_position` for the last resolved logical range, so BH lifetime and cache invalidation (`udf_clear_extent_cache`) are essential to understand.

## `sources/bpf-next/fs/udf/lowlevel.c`
- Small low-level media-query helper file for optical-disc-specific probing.
- `udf_get_last_session()` asks the cdrom layer for multisession start and trusts it only when `xa_flag` is set. `udf_get_last_block()` queries the last written block and falls back to raw block-device size if the cdrom path is unavailable or bogus.
- Dependencies are `blkdev`, `cdrom`, and superblock block-device access.
- Integration role: provides mount/probing support for locating relevant descriptor areas on optical media.
- Risks: returned values depend on device/driver support; fallback to `sb_bdev_nr_blocks()` returns `0` on overflow beyond `udf_pblk_t`, so callers need to treat zero carefully.
- Study notes: this file is policy-light. Its main value is showing where UDF trusts optical-media session metadata versus generic block-device geometry.
