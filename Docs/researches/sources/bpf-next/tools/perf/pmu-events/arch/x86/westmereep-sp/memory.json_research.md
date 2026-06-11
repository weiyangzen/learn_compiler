# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/memory.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/memory.json`
This is a much tighter SP offcore-memory table than the SP cache file, focused specifically on DRAM locality and LLC-miss classification for many request types. Nearly every entry uses `EventCode "0xB7, 0xBB"` plus `MSRIndex "0x1a6,0x1a7"` and exposes aliases like `ANY_DRAM`, `ANY_LLC_MISS`, `LOCAL_DRAM`, and `REMOTE_DRAM` across `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `COREWB`, `DATA_IFETCH`, `DATA_IN`, `DEMAND_*`, `OTHER`, `PF_*`, and `PREFETCH`. Its integration role is a concise locality/DRAM filter set for perf alias generation without the broader cache-hierarchy detail of `cache.json`. Risk remains copy/paste drift; one visible oddity is that the `OTHER` family exposes `REMOTE_DRAM` but no matching `LOCAL_DRAM` alias in this subset, which is worth checking against the intended matrix.
