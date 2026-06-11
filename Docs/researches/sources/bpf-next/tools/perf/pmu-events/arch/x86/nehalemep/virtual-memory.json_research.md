# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/virtual-memory.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/virtual-memory.json`
Defines Nehalem EP virtual-memory/TLB PMU events. The scope is narrow: DTLB load misses, DTLB/STLB/page-walk breakdowns, ITLB misses/flushes, large ITLB hits, and retired load/store/instruction PEBS events related to TLB misses.

Important symbols are the event families `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `LARGE_ITLB.HIT`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`. The file relies mainly on `EventCode`, `UMask`, `Counter`, `PEBS`, and `SampleAfterValue`; unlike the pipeline file it has no offcore MSR programming.

Integration role: a focused virtual-memory event subset for the same Nehalem EP PMU catalog. Dependencies are purely the shared event-schema keys and the model-specific meaning of the TLB-related encodings.

Risks are mostly interpretive: `DTLB_LOAD_MISSES.*` and `DTLB_MISSES.*` look similar but are separate families with different `EventCode` values, so tooling or users can easily conflate them. Study note: prioritize the distinction between raw miss occurrence, STLB hit, completed walk, and PEBS-retired miss attribution.
