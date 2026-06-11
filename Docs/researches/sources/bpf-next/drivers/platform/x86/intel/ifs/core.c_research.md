# Research: sources/bpf-next/drivers/platform/x86/intel/ifs/core.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ifs/core.c`
- Purpose: module init/exit and miscdevice registration for supported IFS test types.
- Important symbols: CPU match table keyed by `X86_FEATURE_CORE_CAPABILITIES`; per-test descriptors `scan_test`, `array_test`, `sbaf_test`; `ifs_devices[]` defines misc node names/groups.
- Dependencies/integration: reads capability MSRs, allocates `ifs_pkg_auth` sized to `topology_max_packages()`, registers only tests exposed by `MSR_INTEGRITY_CAPS`.
- Risks/study notes: generation for array tests comes from CPU ID `driver_data`; partial registration failure triggers `ifs_cleanup()` for all devices.
