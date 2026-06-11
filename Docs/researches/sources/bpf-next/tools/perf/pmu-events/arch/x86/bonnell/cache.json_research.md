# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/cache.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/cache.json`
- Purpose: Bonnell cache and memory-hierarchy PMU definitions focused on L1D/L2 access classes and retired load hit/miss outcomes.
- Important symbols/configuration: many events encode MESI-state distinctions directly in `EventName` and `UMask`, especially `L2_*` families (`L2_LD`, `L2_IFETCH`, `L2_RQSTS`, `L2_REJECT_BUSQ`, `L2_LOCK`). Counter availability is only `0,1`.
- Dependencies: standard perf pmu-events parsing only; no per-unit hybrid split is present here.
- Integration role: supplies Bonnell-specific cache event names that perf can surface without deriving them from architectural events.
- Risks: very granular MESI/demand/prefetch naming can invite double counting if multiple variants are combined; `MEM_LOAD_RETIRED.L2_HIT/MISS` are semantically different from request-side `L2_*` events.
- Study notes: the file mixes request-side, line-in/line-out, bus-busy, and retired-load views of the hierarchy. Treat those as separate measurement layers.
