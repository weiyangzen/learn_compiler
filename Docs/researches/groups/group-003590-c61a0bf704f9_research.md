## `sources/bpf-next/fs/gfs2/rgrp.c`
- Purpose: core GFS2 resource-group allocator and bitmap manager; loads the rindex, instantiates RG bitmaps/LVBs, tracks free/used/dinode/unlinked block states, manages per-inode reservations, performs block allocation/free, and issues FITRIM discards.
- Important symbols/config: `struct gfs2_rbm`, `struct gfs2_extent`, `gfs2_setbit()/gfs2_testbit()/gfs2_bitfit()`, `gfs2_rbm_find()`, `gfs2_blk2rgrpd()`, `compute_bitstructs()`, `gfs2_ri_update()/gfs2_rindex_update()`, `gfs2_rgrp_go_instantiate()`, reservation helpers (`rs_insert`, `gfs2_rs_deltree`, `gfs2_inplace_reserve/release`), allocation/free paths (`gfs2_alloc_blocks`, `__gfs2_free_blocks`, `gfs2_free_di`, `gfs2_unlink_di`), and discard path `gfs2_fitrim()`.
- Dependencies/integration/risk/study notes: tightly coupled to glocks, transactions, quota/statfs updates, metadata I/O, and tracepoints; correctness depends on lock layering (`sd_rindex_spin`, `rd_rsspin`, `rd_mutex`, glock state) plus clone-bitmap consistency and on-disk counters, with many failures escalating to `gfs2_consist_rgrpd()`/withdraw; best study path is rindex load -> RG instantiate/LVB sync -> reservation search -> allocation/free accounting.

## `sources/bpf-next/fs/gfs2/rgrp.h`
- Purpose: public RG allocator header exposing reservation/allocation/free/discard APIs and lightweight RG helpers.
- Important symbols/config: reservation sizing constants `RGRP_RSRV_MINBLKS` and `RGRP_RSRV_ADDBLKS`, `GFS2_AF_ORLOV`, `struct gfs2_rgrp_list`, and inline state helpers `gfs2_rs_active()` and `rgrp_contains_block()`.
- Dependencies/integration/risk/study notes: consumed broadly by allocator, xattr, and superblock code; most exported functions require callers to already understand glock/transaction preconditions, so this header is the map of allocator entry points rather than a standalone policy description.

## `sources/bpf-next/fs/gfs2/super.c`
- Purpose: GFS2 superblock lifecycle and VFS integration: journal index teardown, statfs aggregation/sync, freeze/thaw, inode writeback/dirty handling, inode eviction/delete, unmount, and `super_operations`.
- Important symbols/config: `gfs2_make_fs_rw()/gfs2_make_fs_ro()`, `gfs2_statfs_*`, `gfs2_lock_fs_check_clean()`, `gfs2_write_inode()`, `gfs2_dirty_inode()`, freeze helpers, `gfs2_drop_inode()`, eviction decision flow (`evict_should_delete`, `gfs2_upgrade_iopen_glock`, `evict_unlinked_inode`, `evict_linked_inode`, `gfs2_evict_inode`), and `gfs2_super_ops`.
- Dependencies/integration/risk/study notes: bridges VFS to GFS2 glocks, log, quota, recovery, rgrp, and xattr paths; highest-risk areas are freeze/recovery ordering, memory-pressure delete deferral, and remote-unlink/iopen coordination; study it by following the three eviction cases and the RO/RW transition paths.

## `sources/bpf-next/fs/gfs2/super.h`
- Purpose: superblock-facing declarations plus the supported on-disk format window.
- Important symbols/config: `GFS2_FS_FORMAT_MIN/MAX`, `gfs2_jindex_size()` inline helper, and prototypes for mount-time/statfs/freeze/sysfs helpers used across GFS2.
- Dependencies/integration/risk/study notes: this is the small coordination header tying superblock code to journaling, statfs, sysfs, and xattr handler tables; format constants are relevant to on-disk compatibility-sensitive code such as xattr type validation.

## `sources/bpf-next/fs/gfs2/sys.c`
- Purpose: sysfs control/inspection surface for a mounted GFS2 instance, including generic FS attributes, lock-module controls, tuneables, and uevents.
- Important symbols/config: `struct gfs2_attr`, attribute groups for root attrs (`id`, `status`, `fsname`, `uuid`, `freeze`, `withdraw`, `statfs_sync`, `quota_sync`, `quota_refresh_*`, `demote_rq`), `lock_module` attrs (`proto_name`, `block`, `jid`, `first`, `recover`, etc.), tune attrs (`quota_quantum`, `statfs_slow`, `withdraw_helper_timeout`, etc.), plus `gfs2_sys_fs_add()/del()` and `gfs2_sys_init()/uninit()`.
- Dependencies/integration/risk/study notes: drives helpers in `super.c`, `util.c`, quota, recovery, and glock code; writes are mostly `CAP_SYS_ADMIN` gated but can force freeze/thaw, withdraw, demotion, and recovery, so userspace tooling effectively participates in cluster-state transitions; study with the sysfs group layout and the `KOBJ_ADD`/`KOBJ_OFFLINE` uevent flows.

## `sources/bpf-next/fs/gfs2/sys.h`
- Purpose: narrow public header for sysfs setup/teardown and explicit journal recovery triggering.
- Important symbols/config: `gfs2_sys_fs_add()`, `gfs2_sys_fs_del()`, `gfs2_sys_init()`, `gfs2_sys_uninit()`, `gfs2_recover_set()`.
- Dependencies/integration/risk/study notes: small but important integration seam between mount/unmount code and sysfs/recovery plumbing.

## `sources/bpf-next/fs/gfs2/trace_gfs2.h`
- Purpose: tracepoint definitions for GFS2 locking, journal/log activity, block mapping/allocation, and reservation behavior.
- Important symbols/config: printable-state macros (`glock_trace_name`, `block_state_name`, `show_glock_flags`), reservation trace enums `TRACE_RS_*`, and trace events such as `gfs2_glock_state_change`, `gfs2_demote_rq`, `gfs2_log_flush`, `gfs2_bmap`, `gfs2_iomap_*`, `gfs2_block_alloc`, and `gfs2_rs`.
- Dependencies/integration/risk/study notes: included by operational hot paths like `rgrp.c` and `trans.c`; event field layouts are effectively tooling-facing ABI for tracing scripts, so changes here have observability impact even though they are not normal kernel UAPI.

## `sources/bpf-next/fs/gfs2/trans.c`
- Purpose: transaction lifecycle and log reservation code for GFS2 metadata and journaled-data updates.
- Important symbols/config: `__gfs2_trans_begin()/gfs2_trans_begin()/gfs2_trans_end()`, `gfs2_trans_add_data()/add_databufs()/add_meta()`, revoke handling (`gfs2_trans_add_revoke`, `gfs2_trans_remove_revoke`), helper allocator `gfs2_alloc_bufdata()`, and debug printer `gfs2_print_trans()`.
- Dependencies/integration/risk/study notes: central dependency of allocator, xattr, statfs, and inode update paths; invariants rely on `current->journal_info`, log reservation accounting, buffer pinning, and `bh->b_private` coordination under `sd_log_lock`, with explicit withdrawn/frozen checks to avoid corrupt log state; study the reserve -> touch -> commit/release flow.

## `sources/bpf-next/fs/gfs2/trans.h`
- Purpose: transaction API header plus reservation constants for common metadata objects.
- Important symbols/config: `RES_*` reservation constants, inline `gfs2_rg_blocks()` helper, and transaction function prototypes.
- Dependencies/integration/risk/study notes: callers size transactions from these constants, so misestimation here propagates into log-pressure behavior and allocation paths.

## `sources/bpf-next/fs/gfs2/util.c`
- Purpose: shared utility implementation for assertions, consistency/I/O error reporting, spectator journal cleanliness checks, freeze-glcok helpers, and withdraw processing.
- Important symbols/config: global slab/mempool declarations, `check_journal_clean()`, `gfs2_freeze_lock_shared()/unlock()`, withdraw path (`gfs2_withdraw()`, `gfs2_withdraw_func()`, `do_withdraw()`, `gfs2_offline_uevent()`), and assertion/consistency/error backends such as `gfs2_consist_*` and `gfs2_io_error_*`.
- Dependencies/integration/risk/study notes: heavily used by allocator, superblock, and metadata paths; operational risk is high because these helpers transition the FS into withdrawn/readonly state and coordinate userspace withdraw helpers; study alongside `util.h` macros to see which sites BUG, warn, withdraw, or panic.

## `sources/bpf-next/fs/gfs2/util.h`
- Purpose: logging/assertion/metadata-check macro layer and shared utility declarations.
- Important symbols/config: `fs_*` logging macros, `gfs2_assert*`, `gfs2_consist*`, `gfs2_meta_check()/gfs2_metatype_check()`, `gfs2_withdrawn()`, `gfs2_tune_get()`, and extern cache/workqueue declarations.
- Dependencies/integration/risk/study notes: this header embeds policy: some failures only warn, others withdraw, panic, or `BUG`; metadata validation helpers are on-disk structure guards used before many buffer mutations.

## `sources/bpf-next/fs/gfs2/xattr.c`
- Purpose: full GFS2 extended-attribute implementation, including lookup/list/get/set/remove, stuffed vs unstuffed storage, indirect EA blocks, ACL/security/trusted handlers, and EA fork deallocation.
- Important symbols/config: sizing helpers `ea_calc_size()/ea_check_size()`, scanners `ea_foreach*` and `gfs2_ea_find()`, data I/O `gfs2_iter_unstuffed()`, mutation pipeline `ea_alloc_blk()`, `ea_write()`, `ea_alloc_skeleton()`, `ea_init()`, `ea_set_*`, removal/dealloc helpers, and exported entry points `__gfs2_xattr_set()`, `gfs2_listxattr()`, `gfs2_ea_dealloc()`.
- Dependencies/integration/risk/study notes: depends on glocks, allocator/rgrp, transactions, quota, inode serialization, and superblock format version; risk comes from complex state transitions between stuffed/unstuffed/indirect layouts and multi-step cleanup after partial mutation; study around `ip->i_eattr` and `GFS2_DIF_EA_INDIRECT`.

## `sources/bpf-next/fs/gfs2/xattr.h`
- Purpose: EA layout macros and small data structures shared by the xattr implementation and ACL code.
- Important symbols/config: on-disk navigation macros like `GFS2_EA_REC_LEN`, `GFS2_EA_SIZE`, `GFS2_EA2NAME`, `GFS2_EA2DATA`, `GFS2_EA2DATAPTRS`, `GFS2_EA2NEXT`, and structs `gfs2_ea_request` / `gfs2_ea_location`.
- Dependencies/integration/risk/study notes: these macros encode the EA binary format, so off-by-one/alignment mistakes here would affect all EA walking and mutation logic.

## `sources/bpf-next/fs/hfs/Kconfig`
- Purpose: build-time configuration for the classic HFS filesystem and its KUnit tests.
- Important symbols/config: `HFS_FS` depends on `BLOCK` and selects `BUFFER_HEAD`, `NLS`, `LEGACY_DIRECT_IO`; `HFS_KUNIT_TEST` depends on `HFS_FS && KUNIT` and defaults to `KUNIT_ALL_TESTS`.
- Dependencies/integration/risk/study notes: this is the feature gate for all HFS code in this subset; the only visible test hook here is `string_test`, so coverage for allocator/B-tree code is not evident from this manifest.

## `sources/bpf-next/fs/hfs/Makefile`
- Purpose: object list for the HFS filesystem and optional KUnit test object.
- Important symbols/config: `obj-$(CONFIG_HFS_FS) += hfs.o`, the `hfs-objs` aggregation list, and `obj-$(CONFIG_HFS_KUNIT_TEST) += string_test.o`.
- Dependencies/integration/risk/study notes: establishes that `attr.c`, `bfind.c`, `bitmap.c`, `bnode.c`, and many other objects compose one `hfs` module/built-in object; only `string_test.o` is test-visible here.

## `sources/bpf-next/fs/hfs/attr.c`
- Purpose: exposes classic Macintosh file type and creator codes as HFS xattrs.
- Important symbols/config: `enum hfs_xattr_type`, internal record mutators `__hfs_setxattr()` / `__hfs_getxattr()`, VFS handlers `hfs_xattr_get()` / `hfs_xattr_set()`, and handler table entries `hfs.creator` / `hfs.type`.
- Dependencies/integration/risk/study notes: walks the catalog B-tree via `hfs_find_init()`, `hfs_brec_find()`, and `hfs_bnode_read/write()` to edit `struct hfs_cat_file`; only regular, non-resource-fork files are supported and values must be exactly 4 bytes, so behavior is intentionally narrow.

## `sources/bpf-next/fs/hfs/bfind.c`
- Purpose: search/navigation helpers for HFS B-trees.
- Important symbols/config: `hfs_find_init()/hfs_find_exit()` allocate per-search buffers and lock the appropriate tree mutex, `__hfs_brec_find()` performs in-node binary search, and `hfs_brec_find()/read()/goto()` traverse from root to leaf and then move between records.
- Dependencies/integration/risk/study notes: depends on `hfs_bnode_*` primitives and tree-specific `keycmp`; visible risks are strict validation of key lengths and node layout with `-EINVAL`/`-EIO` on inconsistency, plus lock ownership living inside `hfs_find_data`, so callers must always pair `init`/`exit`.

## `sources/bpf-next/fs/hfs/bitmap.c`
- Purpose: HFS allocation bitmap search and update routines.
- Important symbols/config: `hfs_find_set_zero_bits()` both locates and marks a run of free bits, `hfs_vbm_search_free()` wraps it with `bitmap_lock` and free-block accounting, and `hfs_clear_vbm_bits()` frees ranges back to the volume bitmap.
- Dependencies/integration/risk/study notes: integrates with `HFS_SB(sb)->bitmap`, `bitmap_lock`, `free_ablocks`, and `hfs_bitmap_dirty()`; the scanner intentionally reads in 32-bit chunks and may read past the logical bit-count boundary, so correctness depends on aligned in-memory bitmap layout.

## `sources/bpf-next/fs/hfs/bnode.c`
- Purpose: HFS B-tree node cache, page-backed I/O helpers, validation, hashing, creation/loading, unlinking, and refcounted lifetime management.
- Important symbols/config: offset/length guards, node accessors `hfs_bnode_read/write/clear/copy/move`, debug `hfs_bnode_dump()`, topology update `hfs_bnode_unlink()`, cache/hash helpers `hfs_bnode_findhash()`, `hfs_bnode_find()`, `hfs_bnode_create()`, `hfs_bnode_get()/put()`, and page-backed constructor `__hfs_bnode_create()`.
- Dependencies/integration/risk/study notes: depends on page cache, tree hash locking, and B-tree metadata layout; validation is defensive and turns malformed nodes into `-EIO`, while several write-like helpers assume node/page layout carefully enough that multi-page node correctness is a key study point; follow hash lookup -> page load -> descriptor validation -> refcounted release.
