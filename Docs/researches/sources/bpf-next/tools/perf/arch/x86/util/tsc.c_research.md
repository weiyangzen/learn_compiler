# Research: sources/bpf-next/tools/perf/arch/x86/util/tsc.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/tsc.c`
- Purpose: provides raw `rdtsc()` access and derives TSC frequency for Intel systems.
- Important symbols/configuration: `rdtsc()`, `cpuinfo_tsc_freq()`, and `arch_get_tsc_freq()` which prefers CPUID leaf `0x15` and falls back to parsing `/proc/cpuinfo`.
- Dependencies/integration/risks: depends on x86 CPUID helpers and Intel vendor detection; fallback parsing is fragile because it assumes a `model name ... @ X.XXGHz` format.
