# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/virtual-memory.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/virtual-memory.json`
Defines the reduced Alder Lake-N virtual-memory event subset. Important symbols are all-page-size walk-completion events for load/store/ITLB misses, `ITLB_MISSES.MISS_CAUSED_WALK`, `ITLB_MISSES.PDE_CACHE_MISS`, `LD_HEAD.DTLB_MISS_AT_RET`, and deprecated `MEM_UOPS_RETIRED.DTLB_MISS*` aliases. It integrates into TLB/pagewalk analysis and is a dependency for some formulas in `adln-metrics.json`. Risks: compared with the richer `alderlake/virtual-memory.json`, this file omits core-vs-atom unit distinctions and page-size subevents, so consumers must not assume parity across directories. Study notes: the file looks intentionally minimal, emphasizing walk completions and deprecated migration paths.
