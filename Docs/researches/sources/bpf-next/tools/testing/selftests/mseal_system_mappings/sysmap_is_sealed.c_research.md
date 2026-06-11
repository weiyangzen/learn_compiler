# Research: sources/bpf-next/tools/testing/selftests/mseal_system_mappings/sysmap_is_sealed.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/mseal_system_mappings/sysmap_is_sealed.c`
- Purpose: kselftest that checks whether well-known system mappings in `/proc/self/smaps` carry the `VmFlags: ... sl` seal marker when `KCONFIG_MSEAL_SYSTEM_MAPPINGS=y`.
- Important symbols/config: `VMFLAGS`, `MSEAL_FLAGS`, `FIXTURE_VARIANT_ADD` entries for `[vdso]`, `[vvar]`, `[sigpage]`, `[vectors]`, `[uprobes]`, and `[stack]`; uses `kselftest_harness`.
- Dependencies/integration: reads `/proc/self/smaps` directly and plugs into the selftest harness via `TEST_F(basic, check_sealed)` and `TEST_HARNESS_MAIN`.
- Risks/study notes: `has_mapping()` consumes the shared `FILE *` to EOF, so `mapping_is_sealed()` then starts from the wrong cursor position; `mapping_is_sealed()` also ignores its `name` argument entirely. As written, this test likely under-checks or misreports sealing state.
