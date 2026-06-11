## `sources/bpf-next/fs/ocfs2/xattr.c`
- Purpose: OCFS2 extended-attribute implementation for lookup, list, set/remove, external value storage, indexed xattr trees, refcount/reflink handling, and security/trusted/user handler glue.
- Important symbols: `ocfs2_xattr_search` models a lookup across inode/block/bucket storage; `ocfs2_xa_loc` plus `ocfs2_xa_loc_operations` abstracts three storage backends; `ocfs2_xattr_set_ctxt` carries transaction/allocation/dealloc state; `def_xv` is the default external-value root.
- Storage model: xattrs can live inline in inode body, in a standalone `ocfs2_xattr_block`, or in bucket leaves of an indexed xattr tree. Small values are local; values larger than `OCFS2_XATTR_INLINE_SIZE` are stored in extent-backed external value trees.
- Core flows: `ocfs2_listxattr`, `ocfs2_xattr_get[_nolock]`, `ocfs2_xattr_set[_handle]`, `ocfs2_xattr_remove`, `ocfs2_xattr_attach_refcount_tree`, and `ocfs2_reflink_xattrs` are the main external entry points.
- Dependencies: heavily tied to OCFS2 journaling/allocation/refcount infrastructure (`journal.h`, `alloc.h`, `refcounttree.h`, `suballoc.h`, `uptodate.h`, `buffer_head_io.h`), Linux xattr/security APIs, and ECC validation/recompute for metadata blocks and buckets.
- Integration role: this is the bridge between VFS xattr handlers and OCFS2’s clustered on-disk layout, including space reservation, transaction credit estimation, CoW/refcount handling, and inode feature-bit updates.
- Risks: correctness depends on many restart/extend transaction paths; partial failures intentionally leak clusters rather than persist corrupt xattrs; bucket/index code relies on hash ordering and split/defrag invariants; many `BUG_ON` checks indicate strong assumptions around layout and value placement.
- Study notes: read in layers: inline/block paths first (`ocfs2_xattr_ibody_*`, `ocfs2_xattr_block_*`), then generic mutator logic (`ocfs2_xa_*`), then indexed bucket/tree growth/split helpers, then refcount/reflink code. The most reusable concept is the backend-neutral `ocfs2_xa_loc` abstraction.

## `sources/bpf-next/fs/ocfs2/xattr.h`
- Purpose: public OCFS2 xattr interface and small shared definitions.
- Important symbols: `enum ocfs2_xattr_type` defines OCFS2 namespace indexes; `struct ocfs2_security_xattr_info` carries deferred security-xattr initialization data; `struct ocfs2_xattr_value_buf` wraps the buffer/access-function/value-root triple for external value trees.
- Exported API: list/get/set/remove xattrs, init security xattrs during inode creation, estimate required metadata/credits, attach refcount trees, reflink xattrs, and initialize security/ACLs on cloned inodes.
- Dependencies: requires Linux xattr types plus OCFS2 journaling/allocation/refcount types from other headers included transitively by users.
- Integration role: this header is the contract between `xattr.c` and the rest of OCFS2 inode/create/reflink code.
- Study notes: the most important type here is `ocfs2_xattr_value_buf`; it explains why value-tree helpers in `xattr.c` can operate across inode/block/bucket containers.

## `sources/bpf-next/fs/omfs/Kconfig`
- Purpose: build-time config entry for the OMFS filesystem driver.
- Important configuration: `CONFIG_OMFS_FS` is tristate, depends on `BLOCK`, and selects `BUFFER_HEAD` and `CRC_ITU_T`.
- Integration role: enables the filesystem and ensures required legacy buffer-head I/O and checksum support are compiled in.
- Risk/study note: the help text explicitly frames OMFS as proprietary/legacy media-device storage and notes performance is not a goal; that matches the small, compatibility-focused implementation.

## `sources/bpf-next/fs/omfs/Makefile`
- Purpose: build recipe for OMFS objects.
- Important configuration: `obj-$(CONFIG_OMFS_FS) += omfs.o` and `omfs-y := bitmap.o dir.o file.o inode.o`.
- Integration role: assembles OMFS from four source files, with `inode.o` carrying module registration and the others supplying allocation, directory, and file logic.
- Study note: there are no optional subfeatures here; the implementation is compact and monolithic once enabled.

## `sources/bpf-next/fs/omfs/bitmap.c`
- Purpose: in-memory/on-disk free-space bitmap accounting and allocation.
- Important symbols: `omfs_count_free`, `omfs_allocate_block`, `omfs_allocate_range`, and `omfs_clear_range`; internal helpers `count_run` and `set_run` scan and mutate bitmap runs across bitmap blocks.
- Dependencies: uses `OMFS_SB(sb)` state, `clus_to_blk()` translation, `sb_bread`, Linux bitops, and `s_bitmap_lock` for serialization.
- Integration role: shared allocator for both inode/system blocks and file data; updates both cached bitmap copies (`s_imap`) and persistent bitmap blocks when present.
- Risks: allocation/free code assumes bitmap backing exists and is readable when `s_bitmap_ino > 0`; `set_run()` mutates incrementally across blocks, so I/O failure mid-run can leave partial on-disk updates after cached bits changed.
- Study notes: OMFS allocation policy is simple first-fit run search over the cached bitmap. `min_request`/`max_request` lets inode allocation demand exact mirror counts while file growth can accept smaller runs.

## `sources/bpf-next/fs/omfs/dir.c`
- Purpose: OMFS directory hashing, lookup, insertion, deletion, rename, and iteration.
- Important symbols: `omfs_hash` computes a case-folded bucket hash; `omfs_get_bucket` and `omfs_scan_list` implement bucket-head plus linked-list lookup; `omfs_add_link`/`omfs_delete_entry` mutate directory chains; `omfs_readdir` encodes traversal state in `ctx->pos`.
- Data model: a directory is one inode block with a bucket table starting at `OMFS_DIR_START`; each bucket points to a linked list of inode blocks via `i_sibling`.
- Dependencies: relies on `omfs_bread`, `omfs_iget`, `omfs_new_inode`, `omfs_make_empty`, and `omfs_is_bad`, plus VFS directory helpers like `dir_emit` and `d_splice_alias`.
- Integration role: maps OMFS’s name-based hash chains into standard inode/file operations (`omfs_dir_inops`, `omfs_dir_operations`).
- Risks: `omfs_dir_is_empty()` returns `*ptr != ~0` after the loop, which can dereference past the bucket array if the directory is actually empty; `strncmp(oi->i_name, name, namelen)` does not verify stored-name length beyond the lookup length; delete/add operations are not journaled and depend on dirty-buffer writeback ordering.
- Study notes: readdir position is nonstandard but deliberate: high 12 bits store bucket index + 1, low 20 bits store list position within a bucket. That encoding is central to resumable directory iteration.

## `sources/bpf-next/fs/omfs/file.c`
- Purpose: OMFS regular-file block mapping, extent-table growth/shrink, address-space ops, and truncate/setattr support.
- Important symbols: `omfs_make_empty_table` initializes an extent table with a terminator; `omfs_shrink_inode` frees all extents for truncate-to-zero; `omfs_grow_extent` appends data either by extending the last run or allocating a new run; `omfs_get_block` is the block-mapping callback used by read/write/bmap.
- Data model: file extents live inside the inode block at `OMFS_EXTENT_START`, optionally followed by continuation tables at `OMFS_EXTENT_CONT`; the last extent entry is a terminator/sentinel.
- Dependencies: uses bitmap allocator APIs from `bitmap.c`, structural validation from `omfs_is_bad`, and generic block helpers (`block_read_full_folio`, `mpage_*`, `block_write_begin`, `generic_block_bmap`).
- Integration role: exposes OMFS files through standard page-cache buffered I/O.
- Risks: continuation extent-block creation is explicitly unimplemented (`TODO`), so files can fail growth once the first extent table fills; truncation only supports size 0; no hole support; error handling in allocation paths can leave partially grown metadata dirty in memory until writeback.
- Study notes: `find_block()` is the core logical-to-physical translator. Understanding the terminator convention explains both growth and shrink behavior.

## `sources/bpf-next/fs/omfs/inode.c`
- Purpose: superblock parsing, inode read/write/eviction, mount-option parsing, filesystem registration, and root mount setup.
- Important symbols: `omfs_bread` translates filesystem block numbers via `clus_to_blk`; `omfs_new_inode` allocates mirrored inode blocks; `__omfs_write_inode` rewrites the entire on-disk inode header/body and mirrors it; `omfs_iget` instantiates VFS inodes from on-disk records; `omfs_fill_super` validates and mounts the filesystem.
- Dependencies: uses CRC-ITU-T for header checksums, buffer-head block I/O, VFS fs_context parsing, and OMFS-specific metadata structures from `omfs_fs.h`.
- Integration role: central glue for the whole filesystem: mount-time state in `struct omfs_sb_info`, inode lifetime hooks, and module registration via `register_filesystem`.
- Risks: `omfs_evict_inode()` frees exactly `2` blocks for the inode via `omfs_clear_range(..., 2)` while allocation uses `s_mirrors`, so mirror counts other than 2 would leak or underfree; `omfs_fill_super()` does extensive range checks but trusts several on-disk fields after basic validation; writeback mirrors system blocks synchronously only when requested.
- Study notes: mount parsing is modern `fs_context` style despite the old filesystem design. The checksum path in `omfs_update_checksums()` is important because directory mutations rely on later inode writeback to refresh integrity fields.

## `sources/bpf-next/fs/omfs/omfs.h`
- Purpose: internal OMFS in-memory definitions and cross-file prototypes.
- Important symbols: `struct omfs_sb_info` stores parsed superblock state, cached bitmap pointers, allocation lock, and uid/gid/mask mount options; `clus_to_blk()` performs the filesystem’s cluster-to-buffer-head block translation; `OMFS_SB()` fetches fs-private superblock info.
- Dependencies: includes Linux VFS/module headers plus `omfs_fs.h` for on-disk structures.
- Integration role: shared internal header tying together allocator, directory, file, and inode code.
- Risks: declarations for `omfs_reserve_block` and `omfs_find_empty_block` are present but not implemented in the visible subset, suggesting stale prototypes or missing dead code cleanup.
- Study notes: `s_block_shift` is key: OMFS distinguishes filesystem “blocks” from the smaller Linux buffer-head block size actually used for I/O.

## `sources/bpf-next/fs/omfs/omfs_fs.h`
- Purpose: OMFS on-disk ABI definitions and layout constants.
- Important symbols/configuration: magic values (`OMFS_MAGIC`, `OMFS_IMAGIC`), inode/type tags, layout offsets (`OMFS_DIR_START`, `OMFS_EXTENT_START`, `OMFS_EXTENT_CONT`), and size limits (`OMFS_MAX_BLOCK_SIZE`, `OMFS_MAX_CLUSTER_SIZE`, `OMFS_MAX_BLOCKS`).
- On-disk structs: `omfs_super_block`, `omfs_root_block`, `omfs_header`, `omfs_inode`, `omfs_extent_entry`, and `omfs_extent`.
- Integration role: this header defines the binary layout consumed directly by `inode.c`, `dir.c`, and `file.c`; endian conversion correctness depends on these exact field types and offsets.
- Risks: the filesystem code reads/writes these structs by casting raw block buffers, so alignment, endianness, and bound checks are critical; several fixed offsets imply tight coupling to legacy disk format.
- Study notes: `omfs_header` checksum/XOR fields are the integrity anchor for most metadata. The flexible-array `omfs_extent.e_entry[]` underlies the extent-table parsing logic in `file.c`.
