# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/pipeline.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/pipeline.json`
Pipeline file includes architectural stall aliases plus custom `STALL_FRONTEND_TLB` and `STALL_BACKEND_TLB`, which are required by several AmpereOneX metrics. Frontend-related architectural stall aliases still carry the old errata tag, so derived topdown metrics partly rest on known-problematic raw counters.
