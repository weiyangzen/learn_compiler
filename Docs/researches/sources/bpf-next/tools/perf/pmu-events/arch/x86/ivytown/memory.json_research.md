# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/memory.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/memory.json`
- Purpose: Ivytown memory/latency/offcore-miss event catalog emphasizing memory-order machine clears, PEBS load-latency thresholding, misaligned accesses, and LLC-miss offcore-response filters.
- Important symbols/configuration: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` and `PRECISE_STORE` are PMC3/PEBS-focused and require `MSRIndex: 0x3F6` threshold programming; `OFFCORE_RESPONSE.*LLC_MISS*` events use dual event codes with `MSRIndex`/`MSRValue` encodings to select request and response classes.
- Dependencies: topdown memory formulas rely on the precise memory-source events from `cache.json`, while this file extends them with explicit LLC-miss and remote/local DRAM filters.
- Integration role: augments generic cache/offcore events with precise latency-threshold sampling and richer miss-source decomposition, especially for NUMA and remote-cache analysis.
- Risks: the descriptions include some apparent wording inconsistencies, for example `ALL_DATA_RD.LLC_MISS.ANY_RESPONSE` says “hits the LLC”; the raw naming/filter pair is more trustworthy than the prose.
- Risks: all thresholded `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` variants share the same base event and differ only by MSR threshold, so concurrent collection may collide or need careful programming.
- Study notes: this file is best read as “advanced memory diagnostics”: precise latency buckets, misalignment, and filtered offcore miss provenance.
