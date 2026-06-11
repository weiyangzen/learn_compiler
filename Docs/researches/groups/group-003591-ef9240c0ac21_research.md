## `sources/bpf-next/fs/hfs/brec.c`
- Purpose: low-level HFS B-tree record mutation layer. It computes record/key sizes, inserts/removes records, splits nodes, updates parent separator keys, and grows tree height.
- Important symbols: `hfs_brec_lenoff()` reads offset-table entries from the end of a node; `hfs_brec_keylen()` handles fixed vs variable index keys and `HFS_TREE_BIGKEYS`; `hfs_brec_insert()` and `hfs_brec_remove()` rewrite offset tables plus packed record payloads; `hfs_bnode_split()` halves a full node and rewires sibling links; `hfs_btree_inc_height()` creates a new root.
- Dependencies/integration: relies on `hfs_bnode_*` page-backed node I/O/move/copy helpers, `__hfs_brec_find()` search state, and `struct hfs_find_data` carrying current key/record offsets. It is the mutation core used by catalog and extent operations.
- Risks/study notes: many invariants are manual and layout-sensitive: record offsets grow downward from `node_size`, data grows upward from offset 14, and parent updates assume the first record’s key is the node separator. Error handling includes `panic()` paths for unexpected full-node conditions, so malformed state can escalate hard.

## `sources/bpf-next/fs/hfs/btree.c`
- Purpose: opens/closes HFS B-trees, persists header metadata, and manages the node-allocation bitmap stored inside B-tree header/map nodes.
- Important symbols: `hfs_btree_open()` loads the B-tree inode/fork, reads the header node into page cache, validates `node_size`, `node_count`, and `max_key_len`; `hfs_btree_write()` writes back mutable header fields; `hfs_bmap_reserve()/alloc()/free()` extend the backing file and manipulate allocation bits.
- Dependencies/integration: uses HFS fork metadata from MDB fields, inode mapping ops `hfs_btree_aops`, extent lookup via `hfs_ext_find_block()`, and node cache helpers like `hfs_bnode_find()`/`hfs_bnode_create()`. It underpins all higher-level catalog/extent tree operations.
- Risks/study notes: bitmap walking is byte/bit-order sensitive and assumes specific map-record indices (`record 2` in header, `record 0` in map nodes). Header loading copies raw blocks into a folio before parsing on-disk big-endian fields; mismatched sizes or corrupt extent records abort mount-time tree open.

## `sources/bpf-next/fs/hfs/btree.h`
- Purpose: shared HFS B-tree interface and in-memory type definitions.
- Important symbols: `struct hfs_btree` tracks root/leaf counts, node geometry, hash cache, and `tree_lock`; `struct hfs_bnode` represents a page-backed node with sibling/parent ids and refcounting; `struct hfs_find_data` carries active search cursor state including offsets/lengths.
- Dependencies/integration: includes `hfs_fs.h` for superblock/inode types and exports APIs from `btree.c`, `bnode.c`, `brec.c`, and `bfind.c`. The function-pointer typedef `btree_keycmp` is the pluggable comparator for catalog vs extent trees.
- Risks/study notes: the API exposes raw offset arithmetic and mutable `hfs_find_data`, so callers must respect locking and lifetime rules. `NODE_HASH_SIZE` and bnode hash/refcount behavior are central to cache correctness.

## `sources/bpf-next/fs/hfs/catalog.c`
- Purpose: HFS catalog B-tree record construction and catalog operations for create, lookup-by-CNID, delete, and rename/move.
- Important symbols: `hfs_cat_build_key()` builds parent-id + Mac name keys; `hfs_cat_build_record()` and `hfs_cat_build_thread()` create on-disk file/dir/thread records; `hfs_cat_keycmp()` implements HFS lexical ordering using `hfs_strcmp()`; `hfs_cat_create()/delete()/move()` orchestrate multi-record updates.
- Dependencies/integration: depends on `hfs_find_*` and `hfs_brec_*` for B-tree search/mutation, `hfs_asc2mac()` for name encoding, and inode-level metadata updates (`i_size`, ctime/mtime, dirtying). `hfs_correct_next_unused_CNID()` scans catalog leaf nodes backward to repair `next_id`.
- Risks/study notes: create/delete are multi-step and partially roll back on failure; thread records and main catalog records must stay paired. The CNID repair path trusts leaf ordering and validates key/entry lengths while traversing raw records, so corruption can surface here first.

## `sources/bpf-next/fs/hfs/dir.c`
- Purpose: VFS directory operations for classic HFS.
- Important symbols: `hfs_lookup()` resolves a name through the catalog tree; `hfs_readdir()` emits `.`, `..`, then iterates catalog records under the directory CNID; `hfs_create()/mkdir()/remove()/rename()` bridge VFS mutations to catalog operations.
- Dependencies/integration: uses `hfs_cat_build_key()`, `hfs_brec_read()/goto()`, `hfs_iget()`, and `struct hfs_readdir_data` to keep a stable readdir cursor across concurrent deletions. Exported `hfs_dir_operations` and `hfs_dir_inode_operations` attach this logic to directory inodes.
- Risks/study notes: `i_size` is treated as logical entry count, with positions `0` and `1` reserved for synthetic `.`/`..`; catalog corruption can break that assumption. Readdir validates record sizes/types before emitting, which is important because it reads variable-sized on-disk catalog entries directly.

## `sources/bpf-next/fs/hfs/extent.c`
- Purpose: HFS extent tree logic plus file block mapping, file growth, and truncate/freeing of allocation extents.
- Important symbols: `hfs_ext_keycmp()` and `hfs_ext_build_key()` define extent-tree keys; `hfs_ext_find_block()` translates logical extent offsets; `hfs_ext_write_extent()/read_extent()` maintain an inode-local cached overflow extent record; `hfs_get_block()`, `hfs_extend_file()`, and `hfs_file_truncate()` are the main data-path entry points.
- Dependencies/integration: coordinates with the extent B-tree via `hfs_find_init()`/`hfs_brec_*`, allocation bitmap helpers `hfs_vbm_search_free()`/`hfs_clear_vbm_bits()`, and inode fork state in `struct hfs_inode_info`. Used by page-cache and direct/block I/O paths.
- Risks/study notes: inode fork state spans inline extents plus cached overflow extents, guarded by `extents_lock`; dirty cached extents must be flushed before cache replacement. Several paths assume only three extents per record and use manual block-count arithmetic, so off-by-one or stale-cache bugs would directly affect disk block mapping.

## `sources/bpf-next/fs/hfs/hfs.h`
- Purpose: small HFS-private header for directory iteration state.
- Important symbols: `struct hfs_readdir_data` stores an open-directory list node, owning `struct file *`, and last emitted `hfs_cat_key`.
- Dependencies/integration: included by `hfs_fs.h`; used by `dir.c` and catalog deletion logic to adjust `f_pos` when entries ahead of active iterators are removed.
- Risks/study notes: the cached key is part of the readdir stability contract, so mismatches between emitted order and deletion-side comparisons would desynchronize directory cursors.

## `sources/bpf-next/fs/hfs/hfs_fs.h`
- Purpose: main HFS internal header defining inode/superblock private state and cross-file prototypes/macros.
- Important symbols: `struct hfs_inode_info` holds catalog key, extent caches, resource-fork link, timestamps, and locks; `struct hfs_sb_info` holds MDB buffers, B-tree handles, volume bitmap, count fields, mount options, and delayed-work state; time conversion helpers translate HFS 1904-based timestamps.
- Dependencies/integration: every HFS source file uses `HFS_I()`/`HFS_SB()` accessors and exported subsystem interfaces declared here. It also defines dirty-flag bits for MDB/bitmap persistence and the `sb_bread512` helper for 512-byte HFS sectors atop arbitrary Linux block sizes.
- Risks/study notes: many fields mirror on-disk metadata but live in host endianness; correctness depends on disciplined conversion at boundaries. The header also documents that HFS directory/file counts and `next_id` are maintained as `atomic64_t` with explicit range validation elsewhere.

## `sources/bpf-next/fs/hfs/inode.c`
- Purpose: inode allocation, iget/read/writeback, address-space ops, resource-fork pseudo-entries, and file open/release/fsync/setattr behavior for HFS.
- Important symbols: `hfs_aops`/`hfs_btree_aops` wire `hfs_get_block()` into buffered I/O; `hfs_new_inode()` allocates new CNIDs and initializes file/dir defaults; `hfs_read_inode()` populates VFS inode state from catalog records; `hfs_write_inode()` writes catalog and B-tree metadata back; `hfs_file_lookup()` exposes `"rsrc"` as a synthetic resource-fork inode.
- Dependencies/integration: depends on catalog keys/records, extent writeback, `hfs_btree_write()` for special tree inodes, and superblock dirtying through `hfs_mark_mdb_dirty()`. `hfs_release_folio()` ties page eviction to B-tree node-cache lifetime.
- Risks/study notes: inode writeback has special cases for root/ext/catalog CNIDs and separate handling for resource forks vs main forks. Resource-fork linkage (`rsrc_inode`) and HFS permission emulation are both nonstandard VFS behaviors worth tracing carefully.

## `sources/bpf-next/fs/hfs/mdb.c`
- Purpose: mount-time MDB loading, validation, bitmap/B-tree initialization, and MDB/bitmap commit/teardown.
- Important symbols: `hfs_mdb_get()` discovers the partition/session, sets block size, parses the primary MDB, loads the allocation bitmap, opens extent/catalog B-trees, and enforces read-only fallback on suspicious metadata; `hfs_mdb_commit()` writes dirty MDB, alternate MDB, and bitmap data; `is_hfs_cnid_counts_valid()` checks count overflows.
- Dependencies/integration: drives the whole filesystem bring-up in `super.c`, using `hfs_part_find()`, `hfs_btree_open()`, NLS setup, and delayed writeback hooks. It owns the authoritative copy of mutable global volume counts.
- Risks/study notes: mount logic rewrites the MDB uncleanly-unmounted bits immediately on writable mount, so early failures matter. Alternate MDB handling is best-effort; absent backup MDB only warns, but later overflow-file growth depends on `HFS_FLG_ALT_MDB_DIRTY`.

## `sources/bpf-next/fs/hfs/part_tbl.c`
- Purpose: parser for classic Macintosh partition maps.
- Important symbols: packed on-disk structs `new_pmap` and `old_pmap`; `hfs_part_find()` scans either map format for `"Apple_HFS"` or old `"TFS1"` entries and returns partition start/size.
- Dependencies/integration: used by `hfs_mdb_get()` when the initial probe is not already at an HFS MDB.
- Risks/study notes: it walks raw 512-byte blocks and trusts packed structure layouts and big-endian fields. Partition selection depends on `HFS_SB(sb)->part`, so incorrect option parsing or malformed maps can misdirect the mount.

## `sources/bpf-next/fs/hfs/string.c`
- Purpose: HFS filename hashing and comparison using Macintosh lexical order.
- Important symbols: `caseorder[256]` is the core ordering/folding table; `hfs_hash_dentry()` computes case-insensitive dcache hashes; `hfs_strcmp()` provides ordering consistent with HFS catalog semantics; `hfs_compare_dentry()` checks equality for dcache lookups.
- Dependencies/integration: used by catalog key comparison, dentry ops in `sysdep.c`, and KUnit tests. `EXPORT_SYMBOL_IF_KUNIT` exposes the functions for unit testing without broad runtime export.
- Risks/study notes: semantics are table-driven, not locale-driven. Equality and ordering intentionally cap names at `HFS_NAMELEN`, so any study of lookup bugs should start with this truncation/folding behavior.

## `sources/bpf-next/fs/hfs/string_test.c`
- Purpose: KUnit coverage for HFS string helpers.
- Important symbols: `hfs_strcmp_test()`, `hfs_hash_dentry_test()`, and `hfs_compare_dentry_test()` validate equality, inequality, case folding, hash stability, empty names, and `HFS_NAMELEN` truncation behavior.
- Dependencies/integration: includes `hfs_fs.h`, uses `struct qstr`/`struct dentry`, and imports the KUnit-only symbol namespace.
- Risks/study notes: tests cover API-level behavior but not the full `caseorder` table or catalog integration. The boundary case asserting truncated long-name comparison is especially relevant to dcache and name-mangling semantics.

## `sources/bpf-next/fs/hfs/super.c`
- Purpose: HFS filesystem registration, mount/reconfigure logic, superblock ops, mount-option parsing, and delayed MDB writeback scheduling.
- Important symbols: `hfs_fill_super()` initializes `hfs_sb_info`, loads MDB/B-trees, and resolves the root inode; `hfs_mark_mdb_dirty()` queues delayed commit work; `hfs_sync_fs()`, `hfs_put_super()`, and `hfs_reconfigure()` handle persistence and remount policy; `hfs_param_spec`/`hfs_parse_param()` define supported mount options.
- Dependencies/integration: glues together `mdb.c`, `inode.c`, catalog lookup, NLS loading, and VFS registration. It also owns the inode slab cache lifecycle.
- Risks/study notes: remount-to-rw is gated by clean-unmount and volume-lock bits only. Delayed MDB flushes rely on `work_queued` under `work_lock`; debugging metadata persistence requires tracking both this workqueue path and explicit sync/fsync paths.

## `sources/bpf-next/fs/hfs/sysdep.c`
- Purpose: HFS dentry operations and timezone-sensitive revalidation.
- Important symbols: `hfs_revalidate_dentry()` updates inode timestamps if `sys_tz` changed since the inode was cached; `hfs_dentry_operations` binds `d_revalidate`, `d_hash`, and `d_compare`.
- Dependencies/integration: depends on `HFS_I(inode)->tz_secondswest` and string helpers from `string.c`. Installed as the default dentry ops at mount time.
- Risks/study notes: revalidation is not purely lookup-related; it mutates in-memory timestamps on timezone changes. That makes dentry hits observable state-update points.

## `sources/bpf-next/fs/hfs/trans.c`
- Purpose: translate filenames between HFS Macintosh encoding and VFS-visible names.
- Important symbols: `hfs_mac2asc()` converts disk names to output charset and maps `'/'` to `':'`; `hfs_asc2mac()` performs the inverse and zero-fills the fixed-size HFS name buffer.
- Dependencies/integration: uses optional `nls_disk` and `nls_io` tables from mount options, and is called by catalog key builders and readdir/lookup paths.
- Risks/study notes: conversion is lossy in error cases (`'?'` fallback) and separator mapping is hard-coded. Name length is bounded by fixed HFS limits, so multi-byte NLS conversions can truncate earlier than the VFS name length suggests.

## `sources/bpf-next/fs/hfsplus/Kconfig`
- Purpose: build configuration for HFS+ support and its KUnit tests.
- Important symbols/configuration: `CONFIG_HFSPLUS_FS` enables the filesystem and selects `BUFFER_HEAD`, `NLS`, `NLS_UTF8`, and `LEGACY_DIRECT_IO`; `CONFIG_HFSPLUS_KUNIT_TEST` gates boot-time unit tests under `KUNIT`.
- Dependencies/integration: controls compilation of the HFS+ object set and test object from the accompanying `Makefile`.
- Risks/study notes: the selected `LEGACY_DIRECT_IO` is important because HFS+ still wires direct-I/O codepaths. Test support is separate from production support and defaults on with `KUNIT_ALL_TESTS`.

## `sources/bpf-next/fs/hfsplus/Makefile`
- Purpose: object composition for the HFS+ module and KUnit test artifact.
- Important symbols/configuration: `hfsplus-objs` enumerates the full subsystem, including B-tree, extents, catalog, attributes, xattr, unicode, and partition code; `obj-$(CONFIG_HFSPLUS_KUNIT_TEST)` adds `unicode_test.o`.
- Dependencies/integration: maps directly onto Kconfig symbols and shows that attributes/xattr support is part of the main module, not optional per-file components.
- Risks/study notes: useful as a source map for subsystem boundaries; `attributes.o` and `xattr_*` participation indicates extended attributes are first-class in this HFS+ tree.

## `sources/bpf-next/fs/hfsplus/attributes.c`
- Purpose: HFS+ attributes-tree record management for inline extended attributes.
- Important symbols: cache lifecycle via `hfsplus_create_attr_tree_cache()`; comparator/key builder `hfsplus_attr_bin_cmp_key()` / `hfsplus_attr_build_key()`; CRUD helpers `hfsplus_find_attr()`, `hfsplus_create_attr()`, `hfsplus_delete_attr()`, `hfsplus_replace_attr()`, and `hfsplus_delete_all_attrs()`.
- Dependencies/integration: uses the generic HFS+ B-tree search/mutation layer with attributes-specific search strategies, and marks both the attr-tree inode and target inode dirty after updates. Only inline-data records are actually supported; fork/extents attribute record types are recognized but not implemented.
- Risks/study notes: `hfsplus_attr_build_record()` hard-rejects values above `HFSPLUS_MAX_INLINE_DATA_SIZE`; callers should expect `-E2BIG`, not automatic spill to fork/extents form. Delete paths reread and preserve the search key before removal to avoid B-tree corruption during parent-key updates.

## `sources/bpf-next/fs/hfsplus/bfind.c`
- Purpose: HFS+ B-tree search framework with pluggable record-selection strategies and an extra validated catalog-read helper.
- Important symbols: `hfs_find_init()/exit()` allocate temporary key buffers and lock `tree_lock` with a tree-specific lockdep subclass; `hfs_find_1st_rec_by_cnid()` and `hfs_find_rec_by_key()` are comparator strategies; `__hfs_brec_find()` and `hfs_brec_find()` walk within a node and down the tree; `hfsplus_brec_read_cat()` validates catalog record size by type.
- Dependencies/integration: generic search is reused across catalog, extents, and attributes trees. It depends on `hfs_brec_lenoff()/keylen()`, `hfs_bnode_read()`, and tree comparator callbacks selected at open time.
- Risks/study notes: cursor fields in `struct hfs_find_data` are populated even for partial matches, so callers must interpret `record`/`entrylength` together with return codes. `hfsplus_brec_read_cat()` is a key hardening layer against malformed variable-sized thread records.

## `sources/bpf-next/fs/hfsplus/bitmap.c`
- Purpose: HFS+ allocation-file bit allocator/freeer.
- Important symbols: `hfsplus_block_allocate()` scans bitmap pages for a run of free bits near a goal and marks them allocated; `hfsplus_block_free()` clears a range of bits and updates free-block counts.
- Dependencies/integration: operates on `alloc_file->i_mapping`, guarded by `alloc_mutex`, and dirties MDB state through `hfsplus_mark_mdb_dirty()`. Used by extent growth/truncate paths.
- Risks/study notes: this is raw bitmap manipulation on big-endian `__be32` words with page-crossing scans and partial-word masks, so bit numbering matters. Error handling during page I/O logs critical failures and returns `-EIO`, which can strand allocation state if higher layers are not careful.

## `sources/bpf-next/fs/hfsplus/bnode.c`
- Purpose: page-backed HFS+ B-tree node I/O, caching, validation, lifetime management, and unlink/free behavior.
- Important symbols: `hfs_bnode_read()/write()/clear()/copy()/move()` are the byte-granular primitives; `hfs_bnode_read_key()` understands variable keys and the attributes tree special case; `hfs_bnode_find()` loads/validates descriptors and record-offset tables; `hfs_bnode_put()` frees deleted nodes and optionally zeroes them if the volume attribute requires it.
- Dependencies/integration: core dependency of all HFS+ B-tree code. It ties node ids to pages via `node_size_shift`, uses a hash cache under `hash_lock`, and consults `hfs_bnode_need_zeroout()` based on HFS+ volume-header flags.
- Risks/study notes: many helpers sanitize invalid offsets/lengths through `is_bnode_offset_valid()` and `check_and_correct_requested_length()`, showing explicit hardening against malformed on-disk trees. Node creation and lookup serialize through a `HFS_BNODE_NEW` waitqueue protocol to avoid duplicate loads.

## `sources/bpf-next/fs/hfsplus/brec.c`
- Purpose: HFS+ B-tree record mutation layer, analogous to classic HFS but adapted for big keys and the attributes tree.
- Important symbols: `hfs_brec_keylen()` treats attribute-tree index keys as variable-sized and validates `recoff`; `hfs_brec_insert()/remove()` pack/unpack record payloads; `hfs_bnode_split()` computes split points using descriptor/offset-table sizes instead of hard-coded constants; `hfs_brec_update_parent()` and `hfs_btree_inc_height()` maintain separators and root height.
- Dependencies/integration: built on `hfs_bnode_*`, `__hfs_brec_find(..., hfs_find_rec_by_key)`, and tree flags like `HFS_TREE_VARIDXKEYS`/`HFS_TREE_BIGKEYS`. Used by catalog, extents, and attributes mutations.
- Risks/study notes: compared with classic HFS, this code is more defensive about record offsets and uses 16-bit on-disk key lengths directly. Parent-key rewrite logic still depends on exact packed layout, including the 4-byte child pointer preceding moved separator data.

## `sources/bpf-next/fs/hfsplus/btree.c`
- Purpose: HFS+ B-tree open/close/write plus node-allocation bitmap management and clump-size calculation.
- Important symbols: `hfsplus_calc_btree_clump_size()` derives on-disk tree growth units from volume size and file id; `hfs_btree_open()` validates header geometry/flags and selects the correct comparator for extents, catalog, or attributes trees; `hfs_bmap_*` functions manage the internal node bitmap with page-aware helpers `hfs_bmap_get_map_page()` / `hfs_bmap_test_bit()` / `hfs_bmap_clear_bit()`.
- Dependencies/integration: depends on `hfsplus_iget()` for special metadata files, HFSX case-sensitive flag handling, and the generic bnode/brec layers. It marks a tree read-only if the head-node map bit looks corrupt.
- Risks/study notes: comparator selection is mount-format sensitive: HFSX plus binary key type uses `hfsplus_cat_bin_cmp_key()`, otherwise casefolded compare is used and a superblock flag is set. Bitmap operations write B-tree header metadata immediately via `hfs_btree_write()`, so allocator correctness affects mount-time consistency.

## `sources/bpf-next/fs/hfsplus/catalog.c`
- Purpose: HFS+ catalog key comparison, record construction, lookup by CNID, and catalog create/delete/rename operations.
- Important symbols: `hfsplus_cat_case_cmp_key()` and `hfsplus_cat_bin_cmp_key()` implement HFS+/HFSX lookup semantics; `hfsplus_cat_build_key()` and `_with_cnid()` build normal and thread keys; `hfsplus_cat_set_perms()` maps VFS inode flags/mode/uid/gid into on-disk permission records; `hfsplus_create_cat()/delete_cat()/rename_cat()` coordinate multi-record updates.
- Dependencies/integration: uses HFS+ Unicode conversion, B-tree mutation/search, hidden directory semantics, attributes-tree cleanup, and dirty marking for the catalog-tree inode plus touched directories/inodes.
- Risks/study notes: hardlink support is visible in record construction and rename/delete flows via special file type/creator and hidden-directory indirection. Thread records remain central; failures between thread and main-record updates are the primary consistency hazard.

## `sources/bpf-next/fs/hfsplus/dir.c`
- Purpose: HFS+ directory VFS layer, including lookup, readdir, hardlinks, symlinks, special files, unlink/rmdir, and rename.
- Important symbols: `hfsplus_lookup()` resolves names and follows hidden-directory hardlink indirection; `hfsplus_readdir()` validates typed catalog records and emits converted Unicode names; `hfsplus_link()/unlink()` implement HFS+ hardlinks using hidden directory records and `d_fsdata` CNIDs; `hfsplus_mknod()/create()/mkdir()/symlink()/rename()` bridge VFS operations to catalog updates.
- Dependencies/integration: depends on catalog helpers, Unicode conversion, xattr security initialization, and `hfsplus_cat_write_inode()` persistence of metadata-tree changes. The directory-private cursor `hfsplus_readdir_data` is updated under `open_dir_lock`.
- Risks/study notes: hardlink handling is the most nontrivial integration point; visible dentries may reference auxiliary hidden-directory records rather than the inode’s main CNID. `d_fsdata` is semantically significant here, not just cache scratch space.

## `sources/bpf-next/fs/hfsplus/extents.c`
- Purpose: HFS+ extent-tree logic, block mapping, file growth, truncate, and fork freeing.
- Important symbols: `hfsplus_ext_cmp_key()` and `hfsplus_ext_build_key()` define extent-record ordering; cached overflow state is managed by `__hfsplus_ext_write_extent()`, `__hfsplus_ext_read_extent()`, and `__hfsplus_ext_cache_extent()`; `hfsplus_get_block()`, `hfsplus_file_extend()`, `hfsplus_file_truncate()`, and `hfsplus_free_fork()` are the main allocation/data-path routines.
- Dependencies/integration: uses the allocation bitmap in `bitmap.c`, B-tree search/mutation, inode-local extent cache state under `extents_lock`, and HFS+ dirty-flag conventions for metadata files and regular inodes.
- Risks/study notes: HFS+ extends the classic design to 8 extents per record and 32-bit block counts, but still uses a write-behind cached overflow record whose dirty state can be triggered even on reads. Truncate paths temporarily drop the tree lock around bitmap freeing, so lock ordering and revalidation are important when studying concurrency.
