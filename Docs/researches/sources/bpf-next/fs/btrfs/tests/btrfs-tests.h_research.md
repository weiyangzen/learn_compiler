# Research: sources/bpf-next/fs/btrfs/tests/btrfs-tests.h

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/btrfs-tests.h`
- Purpose: shared test declarations, logging macros, allocation error enum, and cleanup helpers for the Btrfs selftest suite.
- Important symbols: `test_msg`, `test_err`, `test_std_err`; `TEST_ALLOC_*` enum indexes into `test_error[]`; prototypes for every suite and common dummy-object helpers; `DEFINE_FREE(...)` wrappers provide cleanup-friendly auto-free hooks for dummy fs-info and block groups.
- Configuration: almost the entire interface is gated by `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`; otherwise only a stub `btrfs_run_sanity_tests()` returning 0 is exposed. Zoned tests are additionally gated by `CONFIG_BLK_DEV_ZONED`.
- Integration role: gives each test source a common contract without exposing the internal bootstrap details directly.
- Risks: conditional compilation means callers must not assume the test helpers exist outside sanity-test builds; helper APIs expose raw pointers and expect disciplined cleanup.
- Study notes: use this as the manifest for available test suites and common helper contracts before reading individual test files.
