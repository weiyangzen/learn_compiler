# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/cache.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/cache.json`
- Purpose: cache/coherency/offcore memory-source event catalog for Sapphire Rapids core PMU, spanning L1/L2/L3 activity, snoop responses, retired memory ops, and offcore response classification.
- Important symbols/config: common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; advanced qualifiers include `CounterMask`, `EdgeDetect`, `Deprecated`, `Data_LA`, and offcore filter programming via `MSRIndex`/`MSRValue`.
- Notable families: `CORE_SNOOP_RESPONSE.*` for coherence outcomes; `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`; retired memory-source events like `MEM_LOAD_RETIRED.*` / `MEM_LOAD_L3_*`; large `OCR.*` set encoding local/remote/L3/PMM/SNC response filters; `OFFCORE_REQUESTS*` and `SW_PREFETCH_ACCESS.*`.
- Dependencies/integration: several events are only meaningful with platform state or extra programming visible here, especially offcore events using `0x2A,0x2B` plus response-filter MSRs and precise load attribution via `Data_LA`; aliases (`L2_REQUEST.*` vs `L2_RQSTS.*`) and deprecated names must coexist for user-facing compatibility.
- Risks: mixed scopes are easy to misread, e.g. some snoop events count on all hyperthreads of a core, some counters are core-only vs `0..7`; SNC/PMM/CXL-sensitive events change meaning with hardware config; typo-heavy descriptions suggest these JSONs are documentation-grade metadata, not a normalized spec.
- Study notes: learn this file by grouping into coherence, cache fill/evict, retired load/store source attribution, and offcore-response filters; the `MSRValue` patterns are the critical ABI-like part because they encode request/response masks perf must program exactly.
