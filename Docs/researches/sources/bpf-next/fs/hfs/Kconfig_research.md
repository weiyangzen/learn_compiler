# Research: sources/bpf-next/fs/hfs/Kconfig

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/hfs/Kconfig`
- Purpose: build-time configuration for the classic HFS filesystem and its KUnit tests.
- Important symbols/config: `HFS_FS` depends on `BLOCK` and selects `BUFFER_HEAD`, `NLS`, `LEGACY_DIRECT_IO`; `HFS_KUNIT_TEST` depends on `HFS_FS && KUNIT` and defaults to `KUNIT_ALL_TESTS`.
- Dependencies/integration/risk/study notes: this is the feature gate for all HFS code in this subset; the only visible test hook here is `string_test`, so coverage for allocator/B-tree code is not evident from this manifest.
