# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/memory.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/memory.json`
Defines POWER10 memory/TLB/store-side events outside the giant datasource matrix: source-select transfers via PMC1-4, DERAT/DTLB miss page-size variants, L3-miss pending cycles, PTESYNC/LARX/LSU finish points, and TLBIE snoop wait-cycle breakdowns. Important symbols include `PM_XFER_FROM_SRC_PMC*`, `PM_DERAT_MISS*`, `PM_DTLB_MISS*`, `PM_DERAT_MISS_PREF`, `PM_LD_L3MISS_PEND_CYC`, and the `PM_SNOOP_TLBIE_*` wait-state counters. Dependencies are POWER10 MMCR1/MMCR3 semantics and the broader PowerPC MMU/TLB invalidation model. Integration role is detailed memory-side diagnosis, especially address-translation costs and reload-source selection. Risks mirror other PowerPC files: many counters switch meaning depending on MMCR1 demand/prefetch filtering, and some names differ only by page size or ERAT vs TLB level. Study note: the last five TLBIE snoop counters are especially specialized and indicate this file also serves low-level MMU invalidation analysis, not just cache misses.
