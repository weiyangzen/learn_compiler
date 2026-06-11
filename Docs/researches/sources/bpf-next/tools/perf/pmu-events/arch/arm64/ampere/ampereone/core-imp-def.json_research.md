# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/core-imp-def.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/core-imp-def.json`
Large implementation-defined AmpereOne PMU catalog: branch predictor internals (`BPU_*`), frontend/decode stalls (`ICF_*`, `IDR_STALL_*`), issue/execute counters (`IXU_*`, `FSU_*`), LSU/TLB/MMU events, and cache-pipeline diagnostics. This file is the vendor-specific dependency backing many `metrics.json` formulas; visible risks are documentation inconsistencies/duplication in descriptions and the absence of grouping, which makes cross-referencing event families manual.
