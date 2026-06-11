## `sources/bpf-next/fs/ntfs/dir.c`
- Purpose: directory lookup, iteration, emptiness check, open/release, and fsync for NTFS directories. It handles both `$INDEX_ROOT` and `$INDEX_ALLOCATION` for the `$I30` filename index.
- Important symbols: `I30`, `ntfs_lookup_inode_by_name()`, `ntfs_filldir()`, `ntfs_readdir()`, `ntfs_check_empty_dir()`, `ntfs_dir_fsync()`, `ntfs_dir_ops`, plus per-file iterator state in `struct ntfs_file_private` and readahead bookkeeping in `struct ntfs_index_ra`.
- Dependencies: MFT mapping/search (`map_mft_record`, `ntfs_attr_lookup`, `ntfs_attr_get_search_ctx`), index helpers (`ntfs_index_iget`, `ntfs_index_ctx_get`, `ntfs_index_walk_down`, `ntfs_index_next`, `ntfs_index_entry_inconsistent`), name collation/comparison (`ntfs_are_names_equal`, `ntfs_collate_names`), reparse classification, folio/page-cache APIs, and VFS dir emit APIs.
- Integration role: `ntfs_lookup_inode_by_name()` is the low-level name-to-MFT resolver used by higher-level lookup; `ntfs_readdir()` walks index entries in collation order and feeds VFS via `dir_emit`; `ntfs_dir_fsync()` also flushes parent directory index inodes and related NTFS metadata.
- Risks: the root-index and child-index search loops are nearly duplicated, so fixes must be applied twice; lookup relies on careful bounds checking and MST fixups, so any missed invariant becomes corruption-sensitive. `ntfs_readdir()` intentionally converts internal errors into end-of-iteration behavior, which can mask failures from callers. The readahead range merge logic around `start_index - 1 == index` looks suspicious for `unsigned long` and is worth close review.
- Study notes: follow the lookup path in order: `$INDEX_ROOT` scan, optional cached case-insensitive match in `struct ntfs_name`, descend into `$INDEX_ALLOCATION`, then return either exact match or cached case-insensitive result. For iteration, note how `file->private_data` stores a copied index key so a later call can resume with `ntfs_index_lookup()` instead of restarting linearly.

## `sources/bpf-next/fs/ntfs/dir.h`
- Purpose: small public interface for NTFS directory support.
- Important symbols: `struct ntfs_name` packages an MFT reference plus filename metadata for lookup callers; `extern __le16 I30[5]` exposes the `$I30` index name; prototypes for `ntfs_lookup_inode_by_name()` and `ntfs_check_empty_dir()`.
- Dependencies: `inode.h` for NTFS inode types and `struct mft_record`.
- Integration role: this header is the contract used by directory lookup code and callers such as higher-level name resolution.
- Risks: `struct ntfs_name` is `__packed` and ends with a flexible array member, so callers must size allocations precisely and avoid assuming normal alignment.
- Study notes: `type/len/name[]` encode the “long name cached vs DOS name only” convention used by `ntfs_lookup_inode_by_name()` to avoid dcache pollution by short names.

## `sources/bpf-next/fs/ntfs/ea.c`
- Purpose: extended-attribute handling for NTFS EAs, Linux xattrs, WSL metadata EAs (`$LXUID/$LXGID/$LXMOD/$LXDEV`), and optional POSIX ACL storage via EAs.
- Important symbols: `ntfs_write_ea()`, `ntfs_ea_lookup()`, `ntfs_get_ea()`, `ntfs_set_ea()`, `ntfs_ea_get_wsl_inode()`, `ntfs_ea_set_wsl_inode()`, `ntfs_listxattr()`, `ntfs_getxattr()`, `ntfs_setxattr()`, `ntfs_new_attr_flags()`, `ntfs_xattr_handlers[]`, and ACL entry points under `CONFIG_NTFS_FS_POSIX_ACL`.
- Dependencies: NTFS attribute I/O/manipulation (`ntfs_attr_readall`, `ntfs_attr_add/remove/exist`, `ntfs_attr_iget`, `ntfs_inode_attr_pwrite`, `ntfs_attr_truncate`), VFS xattr/ACL helpers, mount flags, and inode dirtying/time update helpers.
- Integration role: maps NTFS EA storage (`AT_EA`, `AT_EA_INFORMATION`) into Linux xattr and ACL hooks, and synchronizes Unix uid/gid/mode semantics through WSL-compatible EAs.
- Risks: EA updates are multi-step (`EA_INFORMATION` and `EA`) and only partially rollback on failure, so mid-update failure can leave metadata inconsistencies. `ntfs_setxattr()` unconditionally updates ctime and marks the inode dirty even when `err` is non-zero. `ntfs_new_attr_flags()` rewrites attribute-record layout for sparse/compressed flags and is sensitive to empty/non-empty and resident/non-resident cases.
- Study notes: `ea_query_length` is treated as the authoritative in-use EA byte count; `ntfs_ea_lookup()` validates each variable-sized EA entry before comparing names. ACL support is just another EA encoding layer, with `posix_acl_{from,to}_xattr()` doing translation.

## `sources/bpf-next/fs/ntfs/ea.h`
- Purpose: public declarations for NTFS EA/xattr/ACL support.
- Important symbols: flag bits `NTFS_EA_UID`, `NTFS_EA_GID`, `NTFS_EA_MODE`; exported xattr handler table `ntfs_xattr_handlers`; WSL EA helpers; `ntfs_listxattr`; ACL prototypes or `NULL` fallbacks when POSIX ACL is disabled.
- Dependencies: VFS xattr and ACL types from included kernel headers elsewhere in the build.
- Integration role: consumed by inode/file code to surface listxattr/get_acl/set_acl hooks and to propagate UID/GID/mode changes into NTFS EAs.
- Risks: the header declares `ntfs_ea_set_wsl_not_symlink()` but no implementation is visible in the provided subset, so its definition must come from elsewhere or this would be a linkage issue.
- Study notes: this header is intentionally thin; most real policy lives in `ea.c`.

## `sources/bpf-next/fs/ntfs/file.c`
- Purpose: regular-file operations: open/release, read/write, fsync, mmap prep, setattr/getattr, ioctl, fallocate/punch/collapse/insert range, splice, and symlink/special-file inode ops tables.
- Important symbols: `ntfs_file_open()`, `ntfs_trim_prealloc()`, `ntfs_file_fsync()`, `ntfs_setattr()`, `ntfs_getattr()`, `ntfs_file_read_iter()`, `ntfs_file_write_iter()`, `ntfs_dio_write_iter()`, `ntfs_file_mmap_prepare()`, `ntfs_fallocate()`, `ntfs_ioctl()`, and exported ops tables `ntfs_file_ops`, `ntfs_file_inode_ops`, `ntfs_symlink_inode_operations`, `ntfs_special_inode_operations`.
- Dependencies: iomap for buffered/direct I/O and SEEK_HOLE/DATA, EA helpers for Unix metadata persistence, reparse handling for symlink targets, block-device discard/flush paths, and NTFS attribute/runlist allocation helpers.
- Integration role: this is the VFS-facing implementation for normal files. It bridges generic Linux I/O paths to NTFS-specific allocation, compression/sparse rules, metadata flushing, and filesystem ioctls.
- Risks: compressed/encrypted files are excluded from several paths (`setattr` size change, DIO, mmap write, fallocate variants), so feature coverage is intentionally partial. Write error recovery manually restores initialized/data size and can diverge if future write-side state grows. `ntfs_file_fsync()` is broad: it syncs parent indices and non-resident named attributes, so failures can come from more than the main data stream.
- Study notes: follow write flow in three branches: compressed non-resident via `ntfs_compress_write()`, non-resident direct I/O via `iomap_dio_rw()`, otherwise buffered iomap write. `ntfs_fallocate()` gates sparse-dependent operations and uses invalidate locking only for modes that structurally shift data.

## `sources/bpf-next/fs/ntfs/index.c`
- Purpose: NTFS B-tree index core: context management, lookup, iteration, insertion, deletion, index-block I/O, `$INDEX_ALLOCATION`/`$BITMAP` management, and root-to-large-index growth.
- Important symbols: `ntfs_index_entry_inconsistent()`, `ntfs_index_ctx_get/put/reinit()`, `ntfs_index_lookup()`, `ntfs_index_add_filename()`, `ntfs_ie_add()`, `ntfs_index_rm()/ntfs_index_remove()`, `ntfs_index_walk_down()`, `ntfs_index_next()`, plus many internal helpers for entry/block manipulation (`ntfs_ie_*`, `ntfs_ib_*`, `ntfs_ir_*`, `ntfs_ibm_*`).
- Dependencies: collation (`ntfs_collate`, filename collation rule constants), attribute lookup/update, MST fixup helpers, index inode opening via `ntfs_index_iget`, bitmap/index-allocation attributes, and MFT dirty tracking.
- Integration role: used by directory lookup/readdir and by inode metadata updates that must rewrite filename entries in directory indexes. It is the structural layer that turns NTFS on-disk indexes into mutable B-tree operations.
- Risks: mutation paths are complex and stateful, with retry-driven control flow (`-EAGAIN`) after splits or root reparenting; callers must relookup after structural changes. Consistency depends on synchronized updates across `$INDEX_ROOT`, `$INDEX_ALLOCATION`, and `$BITMAP`. Iteration helpers like `ntfs_index_walk_down()` do not visibly enforce the `MAX_PARENT_VCN` depth guard used elsewhere, so deep-tree traversal deserves scrutiny.
- Study notes: the main mental model is “lookup returns either exact entry or insertion point.” For growth: small root index can be reparented into a first index block, then later split blocks bubble a median upward. For removal: leaf deletion may recurse upward and can convert a large index back into a root-only leaf.

## `sources/bpf-next/fs/ntfs/index.h`
- Purpose: public index API and the in-memory traversal/update context definition.
- Important symbols: `VCN_INDEX_ROOT_PARENT`, `MAX_PARENT_VCN`, and `struct ntfs_index_context` with pointers to current entry/root/block, parent position/VCN stacks, block geometry, dirty/writeback flags, and collation metadata.
- Dependencies: `attrib.h`, `mft.h`, and VFS headers for shared types.
- Integration role: this context is the shared state object passed through lookup, insert, remove, sync-write, and iteration code across directory, inode, and index modules.
- Risks: `parent_pos[]`/`parent_vcn[]` stack depth is fixed at 32, so overflow handling depends on call sites using the provided helpers correctly.
- Study notes: `data`/`data_len` point inside `entry`; no copy is made. `is_in_root` determines whether callers are editing an in-memory MFT-resident root or a separately buffered index block.

## `sources/bpf-next/fs/ntfs/inode.c`
- Purpose: NTFS inode lifecycle and persistence: inode cache matching/init, normal/attribute/index iget, on-disk MFT parsing, mount-time `$MFT` bootstrap, extent attachment, attribute-list management, low-level attr pread/pwrite, writeback, eviction, and mount option reporting.
- Important symbols: `ntfs_test_inode()`, `ntfs_init_locked_inode()`, `ntfs_iget()/ntfs_attr_iget()/ntfs_index_iget()`, `ntfs_read_locked_inode()`, `ntfs_read_locked_attr_inode()`, `ntfs_read_locked_index_inode()`, `ntfs_read_inode_mount()`, `__ntfs_write_inode()`, `ntfs_inode_sync_filename()`, `ntfs_inode_add_attrlist()`, `ntfs_inode_free_space()`, `ntfs_inode_attr_pread()/pwrite()`, `ntfs_set_vfs_operations()`, and inode destruction helpers.
- Dependencies: almost every NTFS subsystem shown here: attributes, runlists, index handling, EA/ACL/reparse/object-id helpers, iomap, MFT I/O/fixups, attrlist utilities, and VFS inode/page-cache primitives.
- Integration role: this is the central bridge between NTFS on-disk records and Linux inodes. Other modules rely on it to open fake attribute/index inodes, resolve extent records, flush metadata, and expose correct VFS ops based on file type and NTFS flags.
- Risks: mount-time `$MFT` bootstrap is highly delicate and manually stages enough metadata to allow normal inode reading later; corruption handling is intentionally aggressive and often marks the volume erroneous. `ntfs_read_locked_inode()` ignores the return value of `ntfs_ea_get_wsl_inode()`, so malformed/missing WSL EAs can be silently tolerated after `NInoSetHasEA()`. `ntfs_inode_close()` visibly dereferences `ni->ext.base_ntfs_ino` before checking it, which looks unsafe unless callers guarantee extent-only use.
- Study notes: read paths split into three categories: normal inode, fake attribute inode, fake index inode. Writeback also splits: base inodes perform full standard-info and filename-index sync; attribute/extents mostly piggyback on their base inode. The attr-list code is important because many later lookup/move operations assume attributes may live outside the base MFT record.
