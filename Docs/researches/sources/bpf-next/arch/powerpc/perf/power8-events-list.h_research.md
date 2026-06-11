# Research: sources/bpf-next/arch/powerpc/perf/power8-events-list.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power8-events-list.h`
Purpose: curated POWER8 event list used for enum/sysfs generation, including generic perf aliases, cache events, marked-event alternates, and `MEM_ACCESS`.
Key symbols/config: `EVENT()` lines for generic events, load/store/cache/TLB/branch counters, `_ALT` alternatives, and `MEM_ACCESS` as a special profiling event using marked instruction completion.
Dependencies/integration: included by `power8-pmu.c` with different macro expansions; event names become user-visible via sysfs.
Risks/study notes: this is ABI-relevant data; alternate encodings are explicitly named because higher-level code depends on them for schedule flexibility and memory profiling.
