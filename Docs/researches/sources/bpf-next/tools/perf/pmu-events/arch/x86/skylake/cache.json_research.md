# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/cache.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/cache.json`
- Purpose: large Skylake core-cache and offcore PMU event catalog. It covers L1D/L2/L3 activity, retired memory ops, outstanding requests, software prefetches, and the very large `OFFCORE_RESPONSE.*` namespace.
- Important symbols/configuration: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; modifiers include `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Deprecated`, `Errata`, `MSRIndex`, and `MSRValue`. `OFFCORE_RESPONSE` entries are special because they use `EventCode: "0xB7, 0xBB"` plus dedicated MSR programming (`0x1a6,0x1a7`) to encode response filters.
- Dependencies: tightly coupled to Skylake generic counters `0,1,2,3`, to PEBS-capable sampling for `MEM_*_RETIRED` entries, and to offcore-response MSRs for the `OFFCORE_RESPONSE.*` families. It also overlaps semantically with `memory.json` for offcore/miss breakdowns.
- Integration role: this is the main source of cache/memory-hierarchy event names that higher-level metrics can compose into L1/L2/L3 miss, fill-buffer pressure, prefetch efficiency, and latency analyses. The naming patterns are systematic enough for tools to group by prefix such as `L2_RQSTS.*`, `MEM_LOAD_RETIRED.*`, or `OFFCORE_RESPONSE.DEMAND_DATA_RD.*`.
- Risks: many events are easy to misuse because of aliases/deprecation (`L2_LINES_OUT.USELESS_PREF`), errata (`LONGEST_LAT_CACHE.*` with `SKL057`), thread-scope modifiers (`AnyThread`), and threshold semantics via `CounterMask`. The offcore-response matrix is especially brittle because one wrong `MSRValue` changes the encoded response class entirely.
- Study notes: read this file by families, not linearly. The most important patterns are: `L1D_PEND_MISS` for outstanding FB pressure, `L2_RQSTS` for hit/miss/reference breakdowns, `MEM_INST_RETIRED` and `MEM_LOAD_RETIRED` for precise retired memory behavior, and `OFFCORE_RESPONSE` for combinatorial source/snoop/DRAM attribution.
