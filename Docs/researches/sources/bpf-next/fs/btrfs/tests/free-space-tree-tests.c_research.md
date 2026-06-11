# Research: sources/bpf-next/fs/btrfs/tests/free-space-tree-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/free-space-tree-tests.c`
- Purpose: verifies free-space-tree add/remove/merge behavior and consistency across both extent and bitmap on-disk representations.
- Important symbols: `__check_free_space_extents()` inspects free-space-tree items directly and validates them against an expected extent list, including bitmap scanning by sectorsize. `check_free_space_extents()` validates one format, converts to the other with `btrfs_convert_free_space_to_extents/bitmaps()`, and validates again. Test cases cover empty block groups, full removal, front/back/middle removal, and left/right/both/none merge cases. `run_test_both_formats()` executes each scenario in both representations and two alignments.
- Dependencies: uses a dummy root configured as `BTRFS_FREE_SPACE_TREE_OBJECTID`, compat_ro free-space-tree flag setup, free-space-tree search/update helpers, transaction/path helpers, block-group helpers, and on-disk item accessors.
- Integration role: executable validation for the free-space-tree format-conversion logic and mutation correctness, not just the in-memory free-space cache.
- Risks: direct dependence on exact tree-item layout and slot ordering makes the checks representation-sensitive; the tests assume a very small synthetic tree rooted in a single manually allocated leaf.
- Study notes: this file is the clearest guide to the expected equivalence between extent and bitmap free-space-tree formats. The dual-format validation pattern is the core idea.
