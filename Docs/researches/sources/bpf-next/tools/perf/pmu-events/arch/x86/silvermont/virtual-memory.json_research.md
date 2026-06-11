# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/virtual-memory.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/virtual-memory.json`
- Purpose: Silvermont virtual-memory/TLB event set focused on retired DTLB-miss loads and page-walk counts/durations.
- Important symbols/configuration: `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` plus the `PAGE_WALKS.*` family, where `UMask` selects D-side, I-side, combined cycles, or edge-detected walk counts. `EdgeDetect: "1"` marks count-of-walk transitions rather than occupancy.
- Dependencies: standard core PMU parsing plus support for edge-detect qualifiers.
- Integration role: complements the generic fetch/memory stall events with direct TLB walk observability for Silvermont.
- Risks: `PAGE_WALKS.*` count semantics are subtle because edge-detected variants count starts/completions while non-edge variants count active cycles; misuse can produce invalid “average walk latency” calculations.
- Study notes: `PAGE_WALKS.CYCLES / PAGE_WALKS.WALKS` is the obvious derived latency estimate; D-side vs I-side splits make it possible to separate data-translation pressure from instruction-fetch translation pressure.
