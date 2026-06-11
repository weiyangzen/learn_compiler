# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/virtual-memory.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/virtual-memory.json`
This is the SP TLB/page-walk event set, covering DTLB, ITLB, EPT, and precise retired DTLB-miss loads/stores. Important symbols include `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `ITLB_MISS_RETIRED`, `LARGE_ITLB.HIT`, `EPT.WALK_CYCLES`, and retired miss events on `0xCB`/`0xC`. Integration role matches the DP VM file: provide translation-focused perf aliases that can be correlated with cache and pipeline symptoms. Compared with the visible DP file, this subset is slightly narrower in large-page/PDE-specific aliases, so study it as the SP-specific exposed surface rather than assuming full parity.
