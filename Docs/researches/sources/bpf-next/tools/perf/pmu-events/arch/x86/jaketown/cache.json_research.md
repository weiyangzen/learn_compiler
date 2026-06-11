# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/cache.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/cache.json`
- Purpose: describes Jaketown core cache/offcore events spanning L1D, L2, LLC-hit/miss retired-load attribution, lock behavior, request queues, and offcore response MSR-programmed filters.
- Important symbols/configuration: early sections define ordinary `EventCode`/`UMask` cache events (`L1D.*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_REQUESTS*`). The offcore-response section is special: it uses paired `EventCode: 0xB7, 0xBB`, explicit `MSRIndex: 0x1a6,0x1a7`, and `MSRValue` bitmasks to program response filters.
- Dependencies/integration: depends on perf’s support for both normal programmable counters and Intel offcore-response MSR programming. Some events also use `PEBS=1`, `AnyThread=1`, `CounterMask`, or precise `Counter` pinning such as `L1D_PEND_MISS.*` on counter `2`.
- Integration role: this is the main cache/memory hierarchy event source for Jaketown. Higher-level analysis can derive locality, snoop behavior, offcore pressure, and data-source attribution from these names.
- Risks: offcore-response entries are ABI-sensitive because the symbolic event name and the `MSRValue` together define semantics; any parser that strips the MSR fields would silently break meaning. The file also mixes counts, cycle residency, occupancy-style outstanding counts, and PEBS-capable retired events under related names.
- Risks: some names expose subtle distinctions users often miss, e.g. `OFFCORE_REQUESTS` vs `OFFCORE_RESPONSE`, `MEM_LOAD_UOPS_RETIRED.LLC_HIT` vs `MEM_LOAD_UOPS_LLC_HIT_RETIRED.XSNP_*`, and `L2_RQSTS` versus `L2_TRANS`.
- Study notes: read in layers: private-cache events first (`L1D`, `L2`), then retired load/store attribution, then outstanding/offcore request pressure, then offcore-response filter programming for precise source/response slicing.
