# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/virtual-memory.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/virtual-memory.json`
A richer VM/TLB breakdown than Goldmont: load/store/ITLB walks by page size, `*_WALK_PENDING`, `EPT.WALK_PENDING`, `ITLB.MISS`, `MEM_UOPS_RETIRED.DTLB_MISS*`, and `TLB_FLUSHES.STLB_ANY`. It integrates with pipeline/cache events for diagnosing translation overhead and virtualization effects; the main study point is to distinguish completed-walk counters from pending-cycle counters and to aggregate page-size-specific counters deliberately.
