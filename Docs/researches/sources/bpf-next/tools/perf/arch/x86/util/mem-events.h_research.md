# Research: sources/bpf-next/tools/perf/arch/x86/util/mem-events.h

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/mem-events.h`
- Purpose: declares the x86 memory-event tables exported by `mem-events.c`.
- Important symbols/configuration: extern declarations for Intel/AMD base and ldlat/aux variants.
- Dependencies/integration/risks: thin ABI surface for `pmu.c`; correctness depends entirely on `PERF_MEM_EVENTS__MAX` staying consistent with the array definitions.
