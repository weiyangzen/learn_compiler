# Research: sources/bpf-next/fs/btrfs/tests/btrfs-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/btrfs-tests.c`
- Purpose: selftest harness bootstrap for Btrfs sanity tests, including a pseudo filesystem mount, dummy object allocation helpers, and the top-level test runner.
- Important symbols: `test_type` defines a pseudo fs used for test inodes; `btrfs_new_test_inode()` creates regular-file inodes on that mount; `btrfs_alloc_dummy_fs_info()`, `btrfs_alloc_dummy_device()`, `btrfs_alloc_dummy_block_group()`, `btrfs_init_dummy_trans()`, and `btrfs_init_dummy_transaction()` create minimal in-memory objects for unit-style tests. `test_error[]` provides shared error strings.
- Dependencies: uses VFS pseudo-fs setup (`init_pseudo`, `kern_mount`, `register_filesystem`), core Btrfs object initializers, extent-buffer trees, qgroup cleanup, mapping-tree cleanup, and root/device/block-group support from the main fs.
- Integration role: centralizes all common scaffolding used by the test files in this subset. `btrfs_run_sanity_tests()` iterates sectorsize/nodesize combinations and dispatches individual suites such as free-space, extent-io, inode, qgroup, free-space-tree, raid-stripe-tree, delayed-refs, chunk-allocation, extent-map, and zoned tests.
- Risks: dummy `fs_info` is intentionally incomplete, so tests only remain valid if called code paths avoid assumptions about fully mounted state; cleanup is manual and subtle, especially xarray-held extent buffers and device lists; `test_mnt->mnt_sb->s_fs_info` is reused globally.
- Study notes: this file is the right starting point for understanding test environment guarantees. Every per-suite helper implicitly depends on the minimal initialization performed here, not on full on-disk mount semantics.
