## `sources/bpf-next/fs/minix/inode.c`
- Purpose: core Minix filesystem superblock/inode glue for mount, remount, inode cache lifecycle, inode read/writeback, address-space ops, and filesystem registration.
- Important symbols:
  - `minix_fill_super()` parses V1/V2/V3 on-disk superblocks, validates layout with `minix_check_superblock()`, loads inode/zmap bitmaps, installs `minix_sops`, and creates the root dentry.
  - `minix_reconfigure()` handles read-only/read-write remount state transitions via `MINIX_VALID_FS` / `MINIX_ERROR_FS`.
  - `minix_iget()`, `V1_minix_iget()`, `V2_minix_iget()` populate VFS inodes from raw Minix inode formats.
  - `minix_write_inode()`, `V1_minix_update_inode()`, `V2_minix_update_inode()` serialize inode state back to disk.
  - `minix_aops` wires Minix into generic block helpers: `block_read_full_folio`, `mpage_writepages`, `generic_write_end`, `generic_block_bmap`.
- Dependencies/integration:
  - Relies on external Minix helpers from `minix.h` such as `minix_new_block`, `minix_truncate`, `minix_V1_raw_inode`, `V1_minix_get_block`, directory/file ops, and bitmap counting/freeing helpers.
  - Uses generic VFS/block-layer infrastructure heavily: `get_tree_bdev`, `d_make_root`, `block_write_begin`, `mpage_writepages`, `sync_dirty_buffer`, `kill_block_super`.
- Risks/edge cases:
  - `minix_check_superblock()` explicitly rejects nonzero `s_log_zone_size`; zone size must match block size in this implementation.
  - `minix_getattr()` ignores the incoming `idmap` and calls `generic_fillattr(&nop_mnt_idmap, ...)`, so this code path is not idmap-aware.
  - `minix_set_inode()` marks unknown inode modes as bad inodes after a debug printk, so on-disk corruption surfaces late at inode instantiation.
  - V1 size limits are guarded by `s_maxbytes` vs block-mapping depth; V2/V3 rely on larger indirect capacity.
- Study notes:
  - V3 detection is special-cased by reading a magic at offset 24 and then switching blocksize to `m3s->s_blocksize`.
  - Metadata buffer tracking uses `mapping_metadata_bhs` (`mmb_*` helpers) to flush/invalidate indirect metadata associated with an inode.

## `sources/bpf-next/fs/minix/itree_common.c`
- Purpose: generic indirect-block tree implementation shared by Minix V1 and V2 block mapping/truncation code through textual inclusion.
- Important symbols:
  - `Indirect` captures a chain element: pointer slot, cached key, and backing `buffer_head`.
  - `get_branch()` walks the direct/indirect tree, validating the chain under `pointers_lock`; returns either success (`NULL`) or the first missing/failed element.
  - `alloc_branch()` allocates missing indirect/data blocks and initializes parent indirect blocks.
  - `splice_branch()` links a newly allocated branch into the inode atomically under `pointers_lock`.
  - `get_block()` is the main mapper for logical block -> physical block, including create-on-write allocation and retry on concurrent truncate (`-EAGAIN`).
  - `truncate()` and `free_branches()` recursively free data/indirect blocks beyond EOF.
- Dependencies/integration:
  - Expects version-specific definitions from includers: `DEPTH`, `DIRECT`, `block_t`, `block_to_cpu()`, `cpu_to_block()`, `i_data()`, `block_to_path()`.
  - Calls Minix allocation/free helpers and metadata-buffer tracking (`mmb_mark_buffer_dirty`).
  - Feeds filesystem `get_block` and truncate implementations used by `inode.c` address-space ops.
- Risks/edge cases:
  - Concurrency is guarded by a file-local static `pointers_lock`; because this file is included into both V1 and V2 translation units, each gets its own lock instance.
  - Allocation rollback is manual; partial failure frees previously allocated blocks and forgets intermediate buffers.
  - Truncation depends on chain revalidation and retries when truncate races with mapping.
- Study notes:
  - `find_shared()` isolates the highest shared indirect pointer when truncating partial trees.
  - `nblocks()` computes total sectors including indirect blocks, which feeds `stat->blocks` accounting in `inode.c`.

## `sources/bpf-next/fs/minix/itree_v1.c`
- Purpose: Minix V1 specialization of the shared indirect-tree code.
- Important symbols/configuration:
  - `enum { DEPTH = 3, DIRECT = 7 }`: V1 supports 7 direct blocks plus single and double indirect, but no triple indirect.
  - `typedef u16 block_t`: on-disk block numbers are 16-bit host-order values here.
  - `block_to_path()` maps a logical block to direct/single/double-indirect offsets; it rejects negative blocks and blocks beyond `s_maxbytes`.
  - Exports `V1_minix_get_block()`, `V1_minix_truncate()`, `V1_minix_blocks()` as wrappers over common code.
- Dependencies/integration:
  - Includes `itree_common.c` after defining the required version-specific primitives/macros.
  - Uses fixed `BLOCK_SIZE` assumptions in `block_to_path()`.
- Risks/limits:
  - Addressability is tightly constrained by 16-bit block numbers and double-indirect depth.
  - `block_to_path()` hardcodes 512 entries per indirect block, matching 1 KiB block / 2-byte pointers.
- Study notes:
  - This file is mostly a parameterization layer; the real logic lives in `itree_common.c`.

## `sources/bpf-next/fs/minix/itree_v2.c`
- Purpose: Minix V2/V3-style specialization of the shared indirect-tree code with larger block pointers and triple indirection.
- Important symbols/configuration:
  - `enum { DIRECT = 7, DEPTH = 4 }`: adds triple-indirect support.
  - `typedef u32 block_t`: 32-bit host-order block numbers.
  - `INDIRCOUNT(sb)` derives the number of pointers per indirect block from `s_blocksize_bits`.
  - `block_to_path()` maps logical blocks through direct/single/double/triple indirect levels using runtime block size.
  - Exports `V2_minix_get_block()`, `V2_minix_truncate()`, `V2_minix_blocks()`.
- Dependencies/integration:
  - Same include-based relationship with `itree_common.c` as V1, but supports variable block sizes.
  - Used by `inode.c` for all non-V1 inodes.
- Risks/limits:
  - Larger mapping space than V1, but still bounded by `s_maxbytes`; `block_to_path()` returns 0 if the logical block exceeds that bound.
  - Integer expressions for triple-indirect indexing depend on `INDIRCOUNT(sb)` being consistent with on-disk layout.
- Study notes:
  - V2 and V3 share this block-tree machinery; version split in `inode.c` is mostly about inode/superblock formats.

## `sources/bpf-next/fs/minix/minix.h`
- Purpose: Minix filesystem internal header defining in-memory inode/superblock state, exported helper prototypes, version constants, and bitmap bitops.
- Important symbols:
  - `struct minix_inode_info`: embeds V1/V2 block pointer unions, metadata buffer tracking, and `struct inode`.
  - `struct minix_sb_info`: cached superblock fields, bitmap buffer arrays, mount state, and version.
  - `INODE_VERSION(inode)`, `MINIX_V1/V2/V3`, `minix_sb()`, `minix_i()`, `minix_blocks_needed()`.
  - Function prototypes for inode, block, directory, fsync, and truncate operations.
- Dependencies/integration:
  - Pulls in `<linux/minix_fs.h>` for on-disk Minix structs and VFS/pagecache headers for integration types.
  - Serves as the contract between `inode.c`, `namei.c`, block-tree files, and other Minix sources not shown.
- Configuration details:
  - Bitmap helpers switch implementation based on `CONFIG_MINIX_FS_NATIVE_ENDIAN` and `CONFIG_MINIX_FS_BIG_ENDIAN_16BIT_INDEXED`.
  - There is an explicit `#error` for an unsupported byte-order combination.
- Risks/study notes:
  - Endianness handling is compile-time, not dynamic; wrong kernel config would break bitmap interpretation.
  - `mapping_metadata_bhs` presence shows this filesystem tracks metadata buffers separately from pagecache data writes.

## `sources/bpf-next/fs/minix/namei.c`
- Purpose: Minix directory inode operations for lookup, create, link/unlink, mkdir/rmdir, rename, symlink, mknod, and tmpfile.
- Important symbols:
  - `minix_lookup()` bounds filename length against `s_namelen`, resolves inode numbers via `minix_inode_by_name()`, and returns aliases through `d_splice_alias()`.
  - `minix_mknod()`, `minix_tmpfile()`, `minix_symlink()`, `minix_link()`, `minix_mkdir()`, `minix_unlink()`, `minix_rmdir()`, `minix_rename()` implement the actual directory mutations.
  - `minix_dir_inode_operations` registers these hooks with VFS.
- Dependencies/integration:
  - Depends on Minix directory helpers declared in `minix.h`: `minix_add_link`, `minix_find_entry`, `minix_make_empty`, `minix_empty_dir`, `minix_set_link`, `minix_dotdot`.
  - Uses generic helpers like `page_symlink()`, `finish_open_simple()`, link-count helpers, and dentry instantiation helpers.
- Risks/edge cases:
  - Several operations accept `struct mnt_idmap *idmap` but ignore it; `minix_create()` even hardcodes `&nop_mnt_idmap` when calling `minix_mknod()`.
  - `minix_unlink()` and `minix_rmdir()` explicitly treat suspicious link counts as corruption via `minix_error_inode(...); return -EFSCORRUPTED`.
  - `minix_mkdir()` returns `ERR_PTR(err)` even on success via the `out:` path with `err == 0`; callers must expect the filesystem-specific `mkdir` hook contract used by VFS.
- Study notes:
  - Rename handles directory-specific `..` patching through `minix_dotdot()` and `minix_set_link()`.
  - Hard-link and tmpfile support are present, but implementation quality should be read alongside generic VFS idmap expectations in `fs/namei.c`.

## `sources/bpf-next/fs/mnt_idmapping.c`
- Purpose: implementation of mount idmaps used by the VFS to translate inode ownership between filesystem user namespaces and per-mount mappings.
- Important symbols:
  - Global singletons `nop_mnt_idmap` (identity mapping) and `invalid_mnt_idmap` (maps everything to invalid ids).
  - Mapping helpers: `make_vfsuid()`, `make_vfsgid()`, `from_vfsuid()`, `from_vfsgid()`.
  - Lifetime helpers: `alloc_mnt_idmap()`, `mnt_idmap_get()`, `mnt_idmap_put()`.
  - `statmount_mnt_idmap()` serializes mappings for mount reporting.
- Dependencies/integration:
  - Uses `user_namespace` uid/gid maps, `map_id_up/down`, `make_kuid/kgid`, `from_kuid/kgid`, refcounting, and `seq_file`.
  - This is a central dependency for permission/ownership code in `fs/namei.c` and for filesystems that honor `idmap` parameters.
- Risks/edge cases:
  - `copy_mnt_idmap()` rejects a source map with `nr_extents == 0`; the caller must only allocate from fully initialized namespaces.
  - Fast paths rely on pointer identity checks against the two static singleton mappings.
  - Extended maps allocate `forward` and `reverse` arrays separately; partial allocation failure must unwind correctly.
- Study notes:
  - `initial_idmapping()` is just `ns == &init_user_ns`; most helpers optimize identity mappings aggressively.
  - `statmount_mnt_idmap()` emits only mappings resolvable in the caller’s current user namespace.

## `sources/bpf-next/fs/mount.h`
- Purpose: internal VFS mount/mount-namespace structure definitions and inline helpers used by path lookup, propagation, and namespace management.
- Important symbols:
  - `struct mnt_namespace`, `struct mount`, `struct mountpoint`, `struct proc_mounts`.
  - Propagation/internal flags `T_SHARED`, `T_UNBINDABLE`, `T_MARKED`, `T_UMOUNT_CANDIDATE`.
  - Helpers such as `real_mount()`, `mnt_has_parent()`, `is_mounted()`, `detach_mounts()`, `is_local_mountpoint()`, `anon_ns_root()`, `move_from_ns()`, `topmost_overmount()`.
  - `mount_lock` plus `mount_writer` / `mount_locked_reader` lock-guard helpers.
- Dependencies/integration:
  - Included by `fs/namei.c` for mount traversal and namespace-aware path walking.
  - References namespace sequencing, rbtrees, fsnotify hooks, and per-cpu mount reference counters.
- Risks/implementation details:
  - `mnt_pprev_for_sb` steals the low bit for `WRITE_HOLD`, so helper accessors must mask/unmask carefully.
  - Tree bookkeeping (`mnt_last_node`, `mnt_first_node`) is updated manually in `move_from_ns()`.
  - Several invariants are comment-documented rather than type-enforced, especially around namespace locking.
- Study notes:
  - `MNT_NS_INTERNAL` is an `ERR_PTR(-EINVAL)` sentinel distinguishing internal mounts from detached/normal ones.
  - `overmount` support indicates stacked mounts beyond the normal parent/child tree.

## `sources/bpf-next/fs/mpage.c`
- Purpose: generic block-filesystem multipage read/write helpers that aggregate contiguous folios into BIOs and fall back to buffer-head paths when mapping is irregular.
- Important symbols:
  - Read path: `mpage_readahead()`, `mpage_read_folio()`, `do_mpage_readpage()`, `mpage_read_end_io()`.
  - Write path: `__mpage_writepages()`, `mpage_write_folio()`, `mpage_write_end_io()`, `clean_buffers()`.
  - BIO submission helpers: `mpage_bio_submit_read()` / `mpage_bio_submit_write()`.
- Dependencies/integration:
  - Filesystems supply `get_block_t`; Minix connects through `minix_writepages()` and `minix_read_folio()` in `inode.c`.
  - Uses folio APIs, BIO APIs, buffer-head state, writeback control, and block helpers like `block_read_full_folio()` / `block_write_full_folio()`.
- Behavior/risk points:
  - The “fast” path requires contiguous mappings, no mid-folio hole-to-data transitions, and no preexisting awkward buffer state; otherwise it falls back to buffer-head-based helpers (`confused:` path).
  - Read BIOs never intentionally contain partial folios except EOF handling.
  - Writeback zeroes the tail beyond `i_size` on partial-EOF folios before submission.
- Study notes:
  - `BH_Boundary` is used to force earlier BIO submission so indirect-block reads happen in better order.
  - Cached `map_bh` state is reused across adjacent folios to reduce repeated `get_block()` calls.

## `sources/bpf-next/fs/namei.c`
- Purpose: the VFS pathname lookup/open/create/remove/rename implementation, including RCU path walking, dcache lookup, permission checks, idmapped mount support, and many exported helpers/syscalls.
- Important subsystems/symbols:
  - Filename handling: `filename_init()`, `do_getname()`, `getname_flags()`, `putname()`.
  - Permission/idmap logic: `generic_permission()`, `inode_permission()`, `may_linkat()`, `may_create_in_sticky()`, `check_acl()`.
  - Path walking state machine: `struct nameidata`, `path_init()`, `link_path_walk()`, `walk_component()`, `step_into()`, `complete_walk()`, `try_to_unlazy()`.
  - Mount traversal: `follow_up()`, `follow_down()`, `handle_mounts()`, `traverse_mounts()`.
  - Open/create/remove/rename helpers: `lookup_open()`, `do_open()`, `vfs_create()`, `vfs_mkdir()`, `vfs_unlink()`, `vfs_link()`, `vfs_rename()`, plus syscall frontends.
  - Symlink/pagecache helpers: `vfs_readlink()`, `page_get_link()`, `page_symlink()`.
- Dependencies/integration:
  - Pulls in mount internals from `mount.h`, idmap helpers from `mnt_idmapping`, LSM hooks, dcache/inode APIs, ACL code, fsnotify, and many filesystem inode ops.
  - Filesystems like Minix plug into this through `inode_operations`, `file_system_type`, `get_link`, `create/mkdir/unlink/rename`, and `getattr`.
- Security/configuration:
  - Sysctls `protected_symlinks`, `protected_hardlinks`, `protected_fifos`, `protected_regular` enforce policy in sticky directories.
  - `CONFIG_FS_POSIX_ACL` and `CONFIG_DCACHE_WORD_ACCESS` materially change permission and pathname hashing behavior.
- Risks/complexity:
  - RCU/ref-walk transitions are seqcount-sensitive; failures commonly restart with `-ECHILD` or `-ESTALE`.
  - Many helpers rely on subtle locking contracts (`i_rwsem`, `s_vfs_rename_mutex`, mount seqlock) and dentry state invariants.
  - Idmapped mount correctness depends on filesystems actually honoring passed `idmap`; generic VFS code here assumes they do.
- Study notes:
  - `lookup_fast()` is the hot path; slow paths handle revalidation, parallel negative dentry allocation, and filesystem lookup hooks.
  - This file provides the generic `page_symlink` / `page_get_link` helpers that Minix symlinks use directly.
