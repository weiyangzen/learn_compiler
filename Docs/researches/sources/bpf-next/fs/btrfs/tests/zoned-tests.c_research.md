# Research: sources/bpf-next/fs/btrfs/tests/zoned-tests.c

Source group: `group-003546-704a522cb676`
Grouped report: `Docs/researches/groups/group-003546-704a522cb676_research.md`

## `sources/bpf-next/fs/btrfs/tests/zoned-tests.c`

- Purpose: table-driven selftest for `btrfs_load_block_group_by_raid_type()`, validating how zoned block-group allocation state is reconstructed from per-stripe write pointers across SINGLE, DUP, RAID1, RAID0, and RAID10 layouts.
- Important symbols: sentinel write-pointer values `WP_MISSING_DEV` and `WP_CONVENTIONAL`; `load_zone_info_test_vector` encodes test inputs/expected outputs; local `zone_info` models per-stripe state; `test_load_zone_info()` allocates a dummy block group and chunk map, prepares `alloc_offsets`, `active` bitmap, degraded-mount mode, then checks return code and `bg->alloc_offset`; `load_zone_info_tests[]` is the main spec corpus; `btrfs_test_zoned()` runs all vectors.
- Dependencies/integration: uses test allocators with cleanup attributes (`__free`, `AUTO_KFREE`), chunk/block-group helpers, mount-option toggles (`btrfs_set_opt`/`btrfs_clear_opt`), and the zoned allocator path under test.
- Risks/study notes: coverage is strong on layout permutations and degraded/conventional-zone combinations; the file intentionally expects some error logs during negative cases; there is a visible bug in the `active = bitmap_zalloc(...)` failure check, which tests `!zone_info` instead of `!active`; sentinels overload the `alloc_offsets` array, so any future helper contract change around special values would require synchronized test updates.
