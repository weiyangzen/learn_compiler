# Research: sources/bpf-next/tools/perf/arch/x86/util/mem-events.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/mem-events.c`
- Purpose: supplies x86-specific `perf_mem_event` tables for Intel and AMD memory profiling event selection.
- Important symbols/configuration: `perf_mem_events_intel`, `perf_mem_events_intel_aux`, `perf_mem_events_amd`, `perf_mem_events_amd_ldlat`, and `MEM_LOADS_AUX`.
- Dependencies/integration/risks: consumed by PMU init code in `pmu.c`; the format strings encode event syntax directly, so changes in PMU event names/caps must stay aligned with these tables.
