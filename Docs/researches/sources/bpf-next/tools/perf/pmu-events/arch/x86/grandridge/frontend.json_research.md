# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/frontend.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/frontend.json`
Frontend-specific Grand Ridge events are compact: `BACLEARS.ANY`, `FRONTEND_RETIRED.ITLB_MISS`, `ICACHE.ACCESSES`, `ICACHE.MISSES`, and `MS_DECODED.MS_BUSY`. These support the topdown/frontend metrics and complement the broader `TOPDOWN_FE_BOUND.*` definitions in `pipeline.json`; key study note is that `FRONTEND_RETIRED.ITLB_MISS` is a retired-tagged symptom signal, not just a raw frontend miss counter.
