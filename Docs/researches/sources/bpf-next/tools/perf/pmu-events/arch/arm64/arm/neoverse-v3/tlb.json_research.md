# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/tlb.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/tlb.json`
This is the richer Neoverse V3 TLB catalog, extending the V1-style base with walk progress, walk size, software-prefetch distinctions, table-update/step counters, and demand-vs-prefetch splits. Important symbols include `DTLB_WALK_PERCYC`, `L1D_TLB_RW`, `DTLB_HWUPD`, `DTLB_STEP`, `DTLB_WALK_LARGE`, and `ITLB_WALK_PRFM`; dependencies include common architectural naming plus downstream metrics that consume the simpler miss/refill counters. Its role is detailed address-translation observability, and the main risk is semantic subtlety: some walk events count faulting walks, some exclude hardware prefetch, and some classify by resulting page size, so cross-event comparisons require reading the exact wording.
