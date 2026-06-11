# Research: sources/bpf-next/fs/btrfs/tests/chunk-allocation-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/chunk-allocation-tests.c`
- Purpose: focused unit tests for chunk-allocation pending-extent bitmap helpers, specifically `btrfs_find_hole_in_pending_extents()` and `btrfs_first_pending_extent()`.
- Important symbols: `struct pending_extent_test_case` and `find_hole_tests[]` encode search ranges, injected pending extents, and expected hole results; `struct first_pending_test_case` and `first_pending_tests[]` do the same for locating the first pending extent in a range. `test_find_hole_in_pending()` and `test_first_pending_extent()` run the tables under `fs_info->chunk_mutex`.
- Dependencies: depends on dummy fs/device allocation from `btrfs-tests.c`, extent-io-tree bit operations (`btrfs_set_extent_bit`, `btrfs_clear_extent_bit`) using `CHUNK_ALLOCATED`, and chunk allocator helpers declared in `volumes.h`.
- Integration role: validates core search semantics that the chunk allocator uses to avoid collisions with pending allocations, without invoking full chunk allocation flows.
- Risks: coverage is semantic and table-driven but narrow; only one dummy device is exercised; locking correctness is assumed from explicit `chunk_mutex` use in the test and may not catch races outside these helpers.
- Study notes: the test cases document intended behavior very clearly, including overlap-at-start/end, hole selection preference, “largest-too-small hole” behavior, and zero-length input handling.
