# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/virtual-memory.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/virtual-memory.json`
- Purpose: Bonnell virtual-memory and translation event definitions for DTLB/ITLB misses and page walks.
- Important symbols/configuration: `DATA_TLB_MISSES.*`, `ITLB.*`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `PAGE_WALKS.*`. Several events expose both duration (`*_CYCLES`) and count (`*_WALKS`) forms.
- Dependencies: some events are PEBS-capable (`ITLB.MISSES`, `MEM_LOAD_RETIRED.DTLB_MISS`); otherwise standard counter programming.
- Integration role: gives perf Bonnell-specific visibility into translation failures and page-walk overhead.
- Risks: DTLB events distinguish generic miss, load miss, store miss, and L0 DTLB miss; those are related but not interchangeable. Duration and count events need careful ratioing.
- Study notes: unlike Arrow Lake’s richer split by page size and walk phase, Bonnell’s VM file is compact and centered on miss classes plus total page-walk cost.
