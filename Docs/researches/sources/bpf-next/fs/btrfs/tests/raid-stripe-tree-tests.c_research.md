# Research: sources/bpf-next/fs/btrfs/tests/raid-stripe-tree-tests.c

Source group: `group-003546-704a522cb676`
Grouped report: `Docs/researches/groups/group-003546-704a522cb676_research.md`

## `sources/bpf-next/fs/btrfs/tests/raid-stripe-tree-tests.c`

- Purpose: unit tests for RAID stripe tree insert/update/delete behavior using dummy fs state, focused on hole punching, front/tail truncation, adjacent-item spanning deletes, overwrite/update, and full-range removal.
- Important symbols: `RST_TEST_NUM_DEVICES`, `RST_TEST_RAID1_TYPE`, `btrfs_device_by_devid()` for device lookup; each `test_*()` creates one or more stripe extents with `btrfs_insert_one_raid_extent()`, mutates them with `btrfs_delete_raid_extent()`, and validates lookup results through `btrfs_get_raid_extent_offset()`; `tests[]`, `run_test()`, and `btrfs_test_raid_stripe_tree()` form the harness.
- Dependencies/integration: depends on dummy fs/root/device constructors, transaction bootstrap (`btrfs_init_dummy_trans`), RAID stripe tree feature flag setup (`BTRFS_FEATURE_INCOMPAT_RAID_STRIPE_TREE`), and raid mapping structures (`btrfs_io_context`, `btrfs_io_stripe`, `btrfs_chunk_map`-adjacent APIs from included headers).
- Risks/study notes: setup code is highly repetitive, which makes coverage readable but raises maintenance drift risk; the tests validate logical-to-physical rewrites precisely, so they are useful for ABI/format-sensitive behavior; there is at least one visible assertion/message mismatch in `test_punch_hole_3extents()` around the expected third-extent physical address, so failing logs may be misleading; `run_test()` uses `btrfs_alloc_dummy_fs_info(sectorsize, nodesize)`, which differs from the qgroup test call pattern and is worth verifying against the helper signature.
