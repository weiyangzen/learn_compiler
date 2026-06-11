# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/cache.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/cache.json`
- Purpose: Granite Rapids core cache/memory hierarchy event catalog covering L1/L2/L3 behavior, memory-load/store retirement sources, offcore request/latency tracking, software prefetches, and many OCR/offcore-response filters including CXL and SNC distinctions.
- Important symbols/config: Mixes simple architectural encodings (`EventCode`+`UMask`) with offcore-response programming via paired `EventCode: "0x2A,0x2B"` plus `MSRIndex`/`MSRValue`. `Data_LA` appears on latency-attribution retirement events. Several event pairs are explicit aliases (`L2_REQUEST.*` vs `L2_RQSTS.*`).
- Dependencies/integration: Depends on perf supporting offcore response MSR programming and data-source/latency-capable PEBS-style metadata fields. Integrates as a high-level user-facing performance vocabulary for Granite Rapids core cache and memory analysis.
- Risks/study notes: This is the most semantically dense file in the set. Alias pairs must stay synchronized. OCR events are easy to misprogram if the JSON-to-MSR translation changes. The file also mixes raw counting, occupancy-style counts, and retired-source attribution, so consumers must not compare them as if they were the same measurement class.
