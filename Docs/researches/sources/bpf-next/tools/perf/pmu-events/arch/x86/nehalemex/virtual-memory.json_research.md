# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/virtual-memory.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/virtual-memory.json`
Defines Nehalem EX virtual-memory and TLB events, matching the same scope as the Nehalem EP version: DTLB/ITLB misses, STLB hits, completed page walks, ITLB flushes, large ITLB hits, and retired PEBS TLB-miss events for instructions, loads, and stores.

Important symbols are `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `LARGE_ITLB.HIT`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`. The main configuration fields are `EventCode`, `UMask`, `Counter`, `PEBS`, and `SampleAfterValue`.

Integration role: focused Nehalem EX TLB/virtual-memory subset within the PMU event catalog. Dependencies are limited to the shared JSON event schema and the x86 PMU meaning of the encodings.

Risks are modest but mostly about overlap and interpretation: load-miss, generic-miss, and retired-miss families capture different stages of the miss pipeline. Study note: use the non-PEBS entries for raw fault/walk pressure and the PEBS-retired entries for instruction-level attribution.
