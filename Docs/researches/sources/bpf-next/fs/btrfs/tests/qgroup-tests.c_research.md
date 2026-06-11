# Research: sources/bpf-next/fs/btrfs/tests/qgroup-tests.c

Source group: `group-003546-704a522cb676`
Grouped report: `Docs/researches/groups/group-003546-704a522cb676_research.md`

## `sources/bpf-next/fs/btrfs/tests/qgroup-tests.c`

- Purpose: selftests for qgroup accounting on dummy Btrfs state. The file synthesizes extent-tree backrefs, calls root-discovery/accounting helpers, and verifies referenced/exclusive byte counters for simple add/remove and shared-reference scenarios.
- Important symbols: `insert_normal_tree_ref()`, `add_tree_ref()`, `remove_extent_item()`, `remove_extent_ref()` mutate extent/backref items directly; `test_no_shared_qgroup()` checks a single-root extent lifecycle; `test_multiple_refs()` checks shared-to-exclusive transitions across `BTRFS_FS_TREE_OBJECTID` and `BTRFS_FIRST_FREE_OBJECTID`; `btrfs_test_qgroups()` builds dummy `fs_info`, extent root, and fs roots, then runs both tests.
- Dependencies/integration: relies on dummy test infrastructure (`btrfs_alloc_dummy_fs_info/root`, `alloc_test_extent_buffer`, `btrfs_init_dummy_trans`), backref walking (`btrfs_find_all_roots`), qgroup APIs (`btrfs_create_qgroup`, `btrfs_qgroup_account_extent`, `btrfs_verify_qgroup_counts`), and direct tree item insertion/deletion helpers.
- Risks/study notes: tests bypass normal delayed-ref machinery and call `btrfs_qgroup_account_extent()` directly, so coverage is narrow but intentional; reference count increments/decrements are manual and assume the crafted tree shape is valid; the two tests share setup assumptions (`test_multiple_refs()` expects the first qgroup/root from the previous test); the `btrfs_alloc_dummy_fs_info()` argument order here should be cross-checked against other callers in this subset.
