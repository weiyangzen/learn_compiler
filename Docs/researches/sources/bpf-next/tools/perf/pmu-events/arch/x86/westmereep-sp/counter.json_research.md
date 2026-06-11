# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/counter.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/counter.json`
Hardware-capability metadata rather than event aliases. It declares `Unit: "core"`, `CountersNumFixed: "4"`, and `CountersNumGeneric: "4"`, which perf can use to understand available counter resources for this PMU description. Its integration role is foundational: the rest of the JSON event tables assume these counter capacities. A visible consistency point to check is that other provided files reference fixed counters `1-3`, so the fourth fixed counter is not illustrated in this subset.
