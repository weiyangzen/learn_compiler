# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/virtual-memory.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/virtual-memory.json`
- Purpose: TLB/page-walk event table covering DTLB loads/stores, ITLB, EPT walks, and explicit TLB flush activity.
- Important symbols/config: `DTLB_*_MISSES.*` and `ITLB_MISSES.*` consistently expose miss-causes-walk, STLB hit, walk completed, and walk duration; `EPT.WALK_CYCLES` is virtualization-specific; `TLB_FLUSH.*` and `ITLB.ITLB_FLUSH` expose invalidation activity.
- Dependencies/integration: feeds TLB-related metrics in `snb-metrics.json` such as `tma_dtlb_load` and `tma_itlb_misses`; relies on the same perf pmu-events name-to-encoding pipeline as the other JSON tables.
- Risks/study notes: load/store/ITLB families look intentionally parallel, which helps comparison but also makes copy/paste errors hard to spot. Distinguish walk count events from walk duration events when reasoning about latency versus frequency.
