# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/virtual-memory.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/virtual-memory.json`
Declarative TLB/page-walk catalog spanning DTLB, ITLB, and EPT behavior. Important symbols include `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `ITLB_MISS_RETIRED`, `EPT.WALK_CYCLES`, and PEBS-retired miss events for loads/stores (`MEM_LOAD_RETIRED.DTLB_MISS`, `MEM_STORE_RETIRED.DTLB_MISS`). It integrates as the virtual-memory slice of the PMU event set and is meant to be combined with cache/memory and pipeline data when diagnosing translation overhead. Risk is name similarity: `*_WALK_CYCLES` vs `*_WALK_COMPLETED`, and `DTLB_LOAD_MISSES` vs `DTLB_MISSES`, are easy to conflate.
