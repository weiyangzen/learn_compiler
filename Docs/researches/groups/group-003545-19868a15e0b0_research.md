## `sources/bpf-next/fs/btrfs/sysfs.c`
- Purpose: implements Btrfs sysfs surface under `/sys/fs/btrfs`, covering global feature exposure, per-filesystem state, device info, allocation/space-info trees, discard tunables/stats, qgroup views, and lifecycle for creating/removing all related kobjects.
- Important symbols: `struct btrfs_feature_attr` wraps a `kobj_attribute` plus feature-set metadata; `struct raid_kobject` backs per-RAID-profile directories; `BTRFS_ATTR*` and `BTRFS_FEAT_ATTR*` macros generate readonly/readwrite sysfs attributes with consistent naming. `get_features()`/`set_features()` read and mutate compat/compat_ro/incompat superblock flags. `can_modify_feature()` encodes runtime-safe feature toggles.
- Feature integration: `btrfs_feature_attr_show/store()` exposes both kernel-supported features and mounted-fs state. Writes are gated by mounted fs presence, readonly status, and safe-set/safe-clear masks, then mark `BTRFS_FS_NEED_TRANS_COMMIT` and wake `transaction_kthread` instead of committing inline. `init_feature_attrs()` also synthesizes names for unsupported-on-this-kernel bits so unknown on-disk flags still appear.
- Sysfs topology/lifecycle: `btrfs_init_sysfs()` creates the top-level `btrfs` kset and merges static + dynamic feature groups; `btrfs_sysfs_add_fsid()` adds per-FSID roots; `btrfs_sysfs_add_mounted()` populates mounted-only entries like `allocation`, `discard`, `bdi` link, features, and optional debug/qgroups; matching remove functions tear down subtrees and wait on completion-backed releases. Device, space-info, RAID-profile, and qgroup entries each have dedicated `kobj_type`/release flows.
- Dependencies: heavily coupled to `fs_info`, `fs_devices`, `space_info`, `block_group`, `qgroup`, discard controller state, transaction machinery, and superblock accessors from the included Btrfs headers. Uses kernel sysfs/kobject APIs, locking (`spin_lock`, semaphores), atomic/READ_ONCE/WRITE_ONCE patterns, capability checks, and config gates such as `CONFIG_BTRFS_DEBUG`, `CONFIG_BTRFS_EXPERIMENTAL`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_FS_VERITY`.
- Risks: sysfs writes directly mutate live fs state, so safety depends on the safe-set/safe-clear masks being correct; several store paths accept runtime tuning without broader validation beyond type/range checks; kobject removal ordering is subtle and relies on completion callbacks to avoid use-after-free; `addrm_unknown_feature_attrs()` repeatedly merges one-attribute groups, which is easy to misuse if feature arrays or names drift.
- Study notes: follow the file in layers: attribute macro generation, feature-bit handling, per-subsystem attribute groups, then kobject add/remove flows. The most behaviorally important paths are feature writes, chunk-size tuning, read-policy parsing, and add/remove of fsid/device/qgroup trees.

## `sources/bpf-next/fs/btrfs/sysfs.h`
- Purpose: public interface for Btrfs sysfs support and read-policy parsing.
- Important symbols: `enum btrfs_feature_set` defines compat, compat_ro, and incompat namespaces; exported functions cover init/exit, per-fsid mount/unmount hooks, per-device add/remove/update, space-info/RAID exposure, qgroup sysfs management, feature formatting, and `btrfs_read_policy_to_enum()`.
- Dependencies: forward-declares core Btrfs structs and relies on kernel attributes like `__init` and `__cold`. Experimental-only exports are wrapped in `#ifdef CONFIG_BTRFS_EXPERIMENTAL`.
- Integration role: this is the bridge used by other Btrfs subsystems to notify sysfs about lifecycle events such as discovered FSIDs, mounted filesystems, device renumbering, sprout fsid changes, and qgroup creation/deletion.
- Risks: header surface is broad and stateful; callers must match add/remove pairs correctly and respect config-conditional entry points.
- Study notes: pair this header with `sysfs.c` to map each exported lifecycle hook to the concrete directory/attribute creation it triggers.

## `sources/bpf-next/fs/btrfs/tests/btrfs-tests.c`
- Purpose: selftest harness bootstrap for Btrfs sanity tests, including a pseudo filesystem mount, dummy object allocation helpers, and the top-level test runner.
- Important symbols: `test_type` defines a pseudo fs used for test inodes; `btrfs_new_test_inode()` creates regular-file inodes on that mount; `btrfs_alloc_dummy_fs_info()`, `btrfs_alloc_dummy_device()`, `btrfs_alloc_dummy_block_group()`, `btrfs_init_dummy_trans()`, and `btrfs_init_dummy_transaction()` create minimal in-memory objects for unit-style tests. `test_error[]` provides shared error strings.
- Dependencies: uses VFS pseudo-fs setup (`init_pseudo`, `kern_mount`, `register_filesystem`), core Btrfs object initializers, extent-buffer trees, qgroup cleanup, mapping-tree cleanup, and root/device/block-group support from the main fs.
- Integration role: centralizes all common scaffolding used by the test files in this subset. `btrfs_run_sanity_tests()` iterates sectorsize/nodesize combinations and dispatches individual suites such as free-space, extent-io, inode, qgroup, free-space-tree, raid-stripe-tree, delayed-refs, chunk-allocation, extent-map, and zoned tests.
- Risks: dummy `fs_info` is intentionally incomplete, so tests only remain valid if called code paths avoid assumptions about fully mounted state; cleanup is manual and subtle, especially xarray-held extent buffers and device lists; `test_mnt->mnt_sb->s_fs_info` is reused globally.
- Study notes: this file is the right starting point for understanding test environment guarantees. Every per-suite helper implicitly depends on the minimal initialization performed here, not on full on-disk mount semantics.

## `sources/bpf-next/fs/btrfs/tests/btrfs-tests.h`
- Purpose: shared test declarations, logging macros, allocation error enum, and cleanup helpers for the Btrfs selftest suite.
- Important symbols: `test_msg`, `test_err`, `test_std_err`; `TEST_ALLOC_*` enum indexes into `test_error[]`; prototypes for every suite and common dummy-object helpers; `DEFINE_FREE(...)` wrappers provide cleanup-friendly auto-free hooks for dummy fs-info and block groups.
- Configuration: almost the entire interface is gated by `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`; otherwise only a stub `btrfs_run_sanity_tests()` returning 0 is exposed. Zoned tests are additionally gated by `CONFIG_BLK_DEV_ZONED`.
- Integration role: gives each test source a common contract without exposing the internal bootstrap details directly.
- Risks: conditional compilation means callers must not assume the test helpers exist outside sanity-test builds; helper APIs expose raw pointers and expect disciplined cleanup.
- Study notes: use this as the manifest for available test suites and common helper contracts before reading individual test files.

## `sources/bpf-next/fs/btrfs/tests/chunk-allocation-tests.c`
- Purpose: focused unit tests for chunk-allocation pending-extent bitmap helpers, specifically `btrfs_find_hole_in_pending_extents()` and `btrfs_first_pending_extent()`.
- Important symbols: `struct pending_extent_test_case` and `find_hole_tests[]` encode search ranges, injected pending extents, and expected hole results; `struct first_pending_test_case` and `first_pending_tests[]` do the same for locating the first pending extent in a range. `test_find_hole_in_pending()` and `test_first_pending_extent()` run the tables under `fs_info->chunk_mutex`.
- Dependencies: depends on dummy fs/device allocation from `btrfs-tests.c`, extent-io-tree bit operations (`btrfs_set_extent_bit`, `btrfs_clear_extent_bit`) using `CHUNK_ALLOCATED`, and chunk allocator helpers declared in `volumes.h`.
- Integration role: validates core search semantics that the chunk allocator uses to avoid collisions with pending allocations, without invoking full chunk allocation flows.
- Risks: coverage is semantic and table-driven but narrow; only one dummy device is exercised; locking correctness is assumed from explicit `chunk_mutex` use in the test and may not catch races outside these helpers.
- Study notes: the test cases document intended behavior very clearly, including overlap-at-start/end, hole selection preference, “largest-too-small hole” behavior, and zero-length input handling.

## `sources/bpf-next/fs/btrfs/tests/delayed-refs-tests.c`
- Purpose: verifies delayed-ref creation, merging, selection ordering, and teardown for both metadata and data references.
- Important symbols: `ref_head_check` and `ref_node_check` model expected head/node state; `validate_ref_head()` and `validate_ref_node()` compare actual delayed-ref objects against expectations. `simple_tests()` checks one ref at a time across tree/data/shared variants. `merge_tests()` stresses add/drop collapsing, sign changes in `ref_mod`, and elimination of redundant nodes. `select_delayed_refs_test()` verifies adds are selected before drops even when RB-tree ordering might differ.
- Dependencies: uses delayed-ref root/head/node internals, transaction scaffolding, `btrfs_ref` initialization helpers, and manual cleanup helpers `delete_delayed_ref_head()` / `delete_delayed_ref_node()` that directly manipulate RB trees and lists.
- Integration role: acts as a regression net around one of the core transaction accounting structures used by extent reference updates.
- Risks: tests reach into internal data structures and cleanup paths, so they are tightly coupled to representation details; if delayed-ref invariants or selection policies change intentionally, these tests will need synchronized updates.
- Study notes: follow the state machine around `ref_mod`, `total_ref_mod`, and node action. The merge tests are especially useful for understanding when delayed refs collapse to only a head and when a node should still remain.

## `sources/bpf-next/fs/btrfs/tests/extent-buffer-tests.c`
- Purpose: tests leaf item splitting via `btrfs_split_item()` using a manually constructed dummy extent buffer.
- Important symbols: `test_btrfs_split_item()` inserts a single `BTRFS_EXTENT_CSUM_KEY` item containing `"mary had a little lamb"`, splits it once at byte 17 and again at byte 4, then verifies keys, sizes, and payload slices across slots with `btrfs_item_key_to_cpu()`, `btrfs_item_size()`, and `read_extent_buffer()`.
- Dependencies: relies on dummy fs/root/path helpers, `alloc_dummy_extent_buffer()`, leaf-item insertion helper `btrfs_setup_item_for_insert()`, and on-disk accessor helpers from `accessors.h`.
- Integration role: isolates leaf-item mutation logic without tree balancing or transaction complexity, asserting correct in-leaf memmove/key-offset behavior.
- Risks: only covers the easy case where the leaf has enough space and no node split is needed; passing `NULL` trans handles is valid only because of that constrained setup.
- Study notes: useful for understanding how item split offsets change both key offsets and payload slices. The second split intentionally exercises internal memmove of existing items.

## `sources/bpf-next/fs/btrfs/tests/extent-io-tests.c`
- Purpose: broad test coverage for extent I/O helpers: delalloc range finding/locking, clear-bit range discovery, extent-buffer bitmap operations, and extent-buffer memcpy/memmove helpers.
- Important symbols: `process_page_range()` walks folios for lock/unlock/release assertions. `test_find_delalloc()` constructs dirty pagecache + `EXTENT_DELALLOC` ranges and validates `find_lock_delalloc_range()` across overlap/non-overlap cases. `test_find_first_clear_extent_bit()` exercises hole discovery in an `extent_io_tree`. `__test_eb_bitmaps()` checks `extent_buffer_bitmap_set/clear()` against a plain bitmap model, including page-crossing cases. `test_eb_mem_ops()` validates `memcpy_extent_buffer()` and `memmove_extent_buffer()` against shadow memory.
- Dependencies: uses pagecache/folio APIs, inode and io-tree setup, extent-buffer helpers, random byte initialization, and Btrfs extent-state flags like `EXTENT_DELALLOC`, `CHUNK_TRIMMED`, `CHUNK_ALLOCATED`.
- Integration role: protects low-level memory/range primitives that higher filesystem layers depend on for delalloc writeback, bitmap manipulation, and tree-block memory operations.
- Risks: page/folio behavior is environment-sensitive; some expected behavior is intentionally tied to current implementation details, noted in comments; tests can be brittle if lock-range semantics or fallback logic change.
- Study notes: this file is a good map of “unit-ish” invariants for extent I/O code. The bitmap and memmove portions are especially valuable for cross-page correctness.

## `sources/bpf-next/fs/btrfs/tests/extent-map-tests.c`
- Purpose: regression and behavior tests for extent-map insertion, lookup, overlap handling, dropping/splitting, bytes-index ordering, pinned extents, compressed extent adjustment, and reverse mapping from physical to logical.
- Important symbols: `free_extent_map_tree()` tears down an inode extent-map RB tree with debug leak checks. `test_case_1`..`test_case_8` cover specific historical races/regressions around `btrfs_add_extent_mapping()` and `btrfs_drop_extent_map_range()`. `add_compressed_extent()` simplifies compressed-map setup. `test_rmap_block()` builds a chunk map and validates `btrfs_rmap_block()` results using `rmap_test_vector`.
- Dependencies: uses inode extent trees, extent-map/chunk-map allocators, mapping-tree insertion/removal, extent-drop helpers, block-group RAID/chunk mapping, and dummy devices/fs-info.
- Integration role: this is the most concentrated executable documentation for tricky extent-map semantics under overlap and partial-cache population scenarios, especially for concurrency-motivated `-EEXIST` paths.
- Risks: many tests are tied to precise current overlap-adjustment behavior, including returned sub-extent ranges and offsets; if extent-map merging or compressed-adjustment logic evolves, failures may reflect changed policy rather than corruption.
- Study notes: the leading block comments explain the intended race each case simulates. Cases 5, 7, and 8 are strong signals of historically fragile behavior.

## `sources/bpf-next/fs/btrfs/tests/free-space-tests.c`
- Purpose: unit tests for free-space-cache behavior across extent entries, bitmap entries, mixed representations, bitmap-to-extent stealing, and the `free_space_bytes` index.
- Important symbols: `test_extents()`, `test_bitmaps()`, and `test_bitmaps_and_extents()` cover removal/overlap edge cases. `test_steal_space_from_bitmap_to_extent()` validates the optimization that coalesces contiguous free space across extent and bitmap representations so large allocations can succeed. `test_bytes_index()` checks ordering and dynamic reindexing behavior based on total bytes vs `max_extent_size`.
- Dependencies: relies on free-space-cache internals, helper test functions such as `test_add_free_space_entry()` / `test_check_exists()`, dummy block-group/fs/root setup, and block-group free-space control structures.
- Integration role: exercises allocator-visible bookkeeping beneath block-group space allocation, especially around fragmentation and representation changes.
- Risks: several tests override `free_space_ctl->op` to force bitmap use, so they depend on internals rather than just public semantics; the bytes-index expectations are sensitive to current search/reindex policy.
- Study notes: this file is best read as free-space-cache executable design notes. The long stealing test explains why mixed extent/bitmap representation can otherwise hide allocatable contiguous space.

## `sources/bpf-next/fs/btrfs/tests/free-space-tree-tests.c`
- Purpose: verifies free-space-tree add/remove/merge behavior and consistency across both extent and bitmap on-disk representations.
- Important symbols: `__check_free_space_extents()` inspects free-space-tree items directly and validates them against an expected extent list, including bitmap scanning by sectorsize. `check_free_space_extents()` validates one format, converts to the other with `btrfs_convert_free_space_to_extents/bitmaps()`, and validates again. Test cases cover empty block groups, full removal, front/back/middle removal, and left/right/both/none merge cases. `run_test_both_formats()` executes each scenario in both representations and two alignments.
- Dependencies: uses a dummy root configured as `BTRFS_FREE_SPACE_TREE_OBJECTID`, compat_ro free-space-tree flag setup, free-space-tree search/update helpers, transaction/path helpers, block-group helpers, and on-disk item accessors.
- Integration role: executable validation for the free-space-tree format-conversion logic and mutation correctness, not just the in-memory free-space cache.
- Risks: direct dependence on exact tree-item layout and slot ordering makes the checks representation-sensitive; the tests assume a very small synthetic tree rooted in a single manually allocated leaf.
- Study notes: this file is the clearest guide to the expected equivalence between extent and bitmap free-space-tree formats. The dual-format validation pattern is the core idea.

## `sources/bpf-next/fs/btrfs/tests/inode-tests.c`
- Purpose: tests `btrfs_get_extent()` mapping semantics over a deliberately complex synthetic file layout, plus delalloc extent-accounting behavior.
- Important symbols: `insert_extent()` and `setup_file_extents()` manually populate a dummy leaf with inline, regular, hole, prealloc, partially written prealloc, compressed, and implied-hole file extents. `test_btrfs_get_extent()` then walks the layout and validates returned `extent_map` fields such as `disk_bytenr`, `len`, `offset`, compression flags, and hole handling. `test_hole_first()` checks a leading-hole case. `test_extent_accounting()` stresses `outstanding_extents` bookkeeping as delalloc regions are split, merged, and cleared.
- Dependencies: uses inode/root/fs helpers, raw file-extent-item insertion into a dummy leaf, `btrfs_get_extent()`, extent-map helpers, compression flags, and delalloc io-tree operations.
- Integration role: combines tree-item interpretation and inode extent-cache semantics into a high-value regression suite for read mapping and writeback accounting.
- Risks: expectations are tightly coupled to the exact synthetic layout documented in comments; inline and hole semantics intentionally depend on current `btrfs_get_extent()` behavior, including returning requested-length holes in some cases.
- Study notes: read the large layout comment first; it is the key to every subsequent assertion. The file doubles as a compact reference for how Btrfs maps inline, regular, prealloc, compressed, and hole regions into `extent_map` results.
