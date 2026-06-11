# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/cache.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/cache.json`
Emag cache/TLB file combines standard cache/TLB aliases with several custom TLB, BTB, prefetch, and page-walk-cache-hit events. It gives a more implementation-specific memory hierarchy view than the newer AmpereOne files; study note: `L2D_TLB_ACCESS` and `L2I_TLB_ACCESS` are vendor encodings rather than `ArchStdEvent`s.
