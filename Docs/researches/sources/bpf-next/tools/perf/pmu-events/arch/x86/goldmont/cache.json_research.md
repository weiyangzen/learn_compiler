# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/cache.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/cache.json`
- Purpose: Goldmont cache/memory hierarchy PMU alias table, covering L1/L2 behavior, offcore response classification, precise retired memory-load provenance, and queue/backpressure indicators.
- Important symbols/configuration: simple core events include `LONGEST_LAT_CACHE.{REFERENCE,MISS}`, `DL1.DIRTY_EVICTION`, `CORE_REJECT_L2Q.ALL`, `L2_REJECT_XQ.ALL`, and retired-memory PEBS events under `MEM_LOAD_UOPS_RETIRED.*` / `MEM_UOPS_RETIRED.*`. The biggest feature is the `OFFCORE_RESPONSE.*` family on `EventCode 0xB7`, which pairs `MSRIndex: "0x1a6,0x1a7"` (or `0x1a6`) with explicit `MSRValue` request/response filters.
- Dependencies: depends on perf supporting offcore-response event synthesis from JSON fields, including auxiliary MSR programming. PEBS-capable events also depend on precise sampling support (`PEBS: "2"`, `Data_LA: "1"`).
- Integration role: this is the main Goldmont cache hierarchy description file and likely the source for most memory-latency and coherence analysis in perf on that microarchitecture.
- Risks: the offcore section is dense and encoding-heavy; incorrect edits to `MSRValue` silently change request/response matching. Some events are duplicated for both offcore MSRs by design, while a few use only `0x1a6`; tooling must respect that distinction. The file mixes demand, prefetch, code, RFO, streaming-store, and outstanding-cycle semantics under the same `OFFCORE_RESPONSE` umbrella, so name parsing matters.
- Study notes: split the file into four layers: cache hit/miss summaries, precise retired load/store provenance, generic `OFFCORE_RESPONSE`, and filtered offcore subevents. The `MSRValue` patterns are the most ABI-sensitive content here.
