# Research: sources/bpf-next/fs/ext4/extents-test.c

Source group: `group-003568-3baba52ee95c`
Grouped report: `Docs/researches/groups/group-003568-3baba52ee95c_research.md`

## `sources/bpf-next/fs/ext4/extents-test.c`
- Purpose: KUnit white-box tests for extent split/conversion behavior, including the fallback zeroout path when extent insertion fails.
- Important symbols/configuration:
  - Test harness state: global `k_ctx` containing a synthetic `ext4_inode_info` and a fake backing-data buffer.
  - Parameterized expectations: `kunit_ext_test_param`, `kunit_ext_state`, `kunit_ext_data_state`, and the large static parameter arrays.
  - Stubbed hooks: `__ext4_ext_dirty_stub()`, `ext4_ext_insert_extent_stub()` returning `-ENOSPC`, `ext4_ext_zeroout_stub()`, `ext4_issue_zeroout_stub()`.
  - Harness setup/teardown: `extents_kunit_init()`, `extents_kunit_exit()`.
  - Core test driver: `test_split_convert()` and `ext4_map_create_blocks_helper()`.
- Dependencies:
  - KUnit core and static stubs, ext4 extent helpers from `ext4.h` / `ext4_extents.h`, extent status tree helpers, VFS superblock setup.
  - Uses `CONFIG_EXT4_KUNIT_TESTS`-exposed test entry points such as `ext4_ext_space_root_idx_test()` and `ext4_split_convert_extents_test()`.
- Integration role:
  - Tests both low-level split/convert logic and higher-level `ext4_map_create_blocks()`-driven flows.
  - Verifies synchronization between on-disk-like extent records and extent status cache, except where `EXT4_EX_NOCACHE` intentionally bypasses cache effects.
  - Exercises the fallback policy where failed insertion causes zeroing and whole-extent conversion rather than tree split persistence.
- Risks:
  - Test uses a minimal fake superblock/inode setup; it validates targeted logic, not full integration with journal, allocator, or disk IO.
  - Global `k_ctx` makes the suite stateful; safe in KUnit’s model here, but it is not a pattern for concurrent test execution.
  - Zeroout behavior is simulated in memory, so correctness is limited to logical range selection and data-preservation expectations visible in these stubs.
- Study notes:
  - Good entry point for understanding extents semantics because expectations are explicit: start state, operation flags, expected extents, expected data zeroing.
  - The test matrix distinguishes:
    - unwritten -> written conversion,
    - written -> unwritten conversion,
    - direct split path vs zeroout fallback,
    - low-level split function vs higher-level map/create path.
  - The comments document the intended behavior more clearly than the production code likely does; use this file as a behavioral spec.
