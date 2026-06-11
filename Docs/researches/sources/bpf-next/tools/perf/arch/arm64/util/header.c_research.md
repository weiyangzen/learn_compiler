# Research: sources/bpf-next/tools/perf/arch/arm64/util/header.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/header.c`
- Purpose: arm64 CPU ID acquisition and comparison helpers.
- Important symbols: `_get_cpuid()`, `get_cpuid()`, `get_cpuid_str()`, `strcmp_cpuid_str()`.
- Dependencies: sysfs mountpoint helper, `perf_cpu_map`, MIDR bitfield macros.
- Integration role: supports PMU/decoder decisions and tests that need CPU model/version matching.
- Risks/study notes: `get_cpuid()` leaks `perf_cpu_map` on early success in the visible code path; comparison logic masks out variant/revision first, then treats revision as semver-like `(variant, revision)` ordering.
