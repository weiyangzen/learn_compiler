# Research: sources/bpf-next/fs/btrfs/tests/free-space-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/free-space-tests.c`
- Purpose: unit tests for free-space-cache behavior across extent entries, bitmap entries, mixed representations, bitmap-to-extent stealing, and the `free_space_bytes` index.
- Important symbols: `test_extents()`, `test_bitmaps()`, and `test_bitmaps_and_extents()` cover removal/overlap edge cases. `test_steal_space_from_bitmap_to_extent()` validates the optimization that coalesces contiguous free space across extent and bitmap representations so large allocations can succeed. `test_bytes_index()` checks ordering and dynamic reindexing behavior based on total bytes vs `max_extent_size`.
- Dependencies: relies on free-space-cache internals, helper test functions such as `test_add_free_space_entry()` / `test_check_exists()`, dummy block-group/fs/root setup, and block-group free-space control structures.
- Integration role: exercises allocator-visible bookkeeping beneath block-group space allocation, especially around fragmentation and representation changes.
- Risks: several tests override `free_space_ctl->op` to force bitmap use, so they depend on internals rather than just public semantics; the bytes-index expectations are sensitive to current search/reindex policy.
- Study notes: this file is best read as free-space-cache executable design notes. The long stealing test explains why mixed extent/bitmap representation can otherwise hide allocatable contiguous space.
