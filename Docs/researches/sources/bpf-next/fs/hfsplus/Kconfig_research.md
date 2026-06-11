# Research: sources/bpf-next/fs/hfsplus/Kconfig

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/Kconfig`
- Purpose: build configuration for HFS+ support and its KUnit tests.
- Important symbols/configuration: `CONFIG_HFSPLUS_FS` enables the filesystem and selects `BUFFER_HEAD`, `NLS`, `NLS_UTF8`, and `LEGACY_DIRECT_IO`; `CONFIG_HFSPLUS_KUNIT_TEST` gates boot-time unit tests under `KUNIT`.
- Dependencies/integration: controls compilation of the HFS+ object set and test object from the accompanying `Makefile`.
- Risks/study notes: the selected `LEGACY_DIRECT_IO` is important because HFS+ still wires direct-I/O codepaths. Test support is separate from production support and defaults on with `KUNIT_ALL_TESTS`.
