# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/other.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/other.json`
- Purpose: miscellaneous Silvermont front-end stall events that do not fit the narrower category splits.
- Important symbols/configuration: `FETCH_STALL.ALL` and `FETCH_STALL.ITLB_FILL_PENDING_CYCLES`, both under `EventCode 0x86` with different `UMask` values.
- Dependencies: overlaps semantically with `frontend.json` and `virtual-memory.json`; standard core PMU schema only.
- Integration role: exposes top-level fetch-stall attribution so perf can separate “any fetch starvation” from ITLB-specific starvation.
- Risks: file naming is broad, but contents are narrow; related `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` lives in `cache.json`, so event discovery by category is fragmented.
- Study notes: these events count stall cycles, not miss counts; pair with `ICACHE.MISSES` or `PAGE_WALKS.I_SIDE_*` to move from symptom to cause.
