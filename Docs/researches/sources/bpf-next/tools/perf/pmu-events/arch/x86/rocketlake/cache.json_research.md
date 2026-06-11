# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/cache.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/cache.json`
- Purpose: Rocket Lake cache/memory-hierarchy event catalog spanning L1/L2/L3 behavior, load/store retirement by data source, offcore requests, software prefetches, and offcore-response filter (`OCR.*`) encodings.
- Important fields: standard PMU keys plus `Data_LA` for load/store attribution and many `MSRIndex`/`MSRValue` pairs for `OCR.*` events. `EventCode` can be a pair (`"0xB7, 0xBB"`) for offcore-response setup.
- Notable symbol groups: `L1D_*`, `L2_LINES_*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.MISS`, `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `OFFCORE_REQUESTS*`, `OCR.*`, `SQ_MISC.*`, `SW_PREFETCH_ACCESS.*`.
- Dependencies/configuration: `OCR.*` entries clearly depend on extra MSR programming and encode request class plus response filters in `MSRValue`; `OFFCORE_REQUESTS_OUTSTANDING.*` uses `CounterMask` to distinguish occupancy from “cycles with at least one” forms.
- Integration role: Rocket Lake’s main cache/offcore taxonomy, tying together on-core cache misses, retired memory-source attribution, and filtered uncore-facing request classes.
- Risks: this is the densest file in the set. `OCR.*` names differ only in suffix while `MSRValue` changes substantially, so transcription or generator bugs would be hard to spot; `DRAM` and `LOCAL_DRAM` pairs use the same visible `MSRValue` here; `Data_LA` events imply special sampling/address capabilities that generic consumers may ignore.
- Study notes: treat the file in layers: on-core cache events (`L1D_*`, `L2_*`), retired-source attribution (`MEM_*RETIRED*`), then offcore request generation (`OFFCORE_REQUESTS*`) and finally response-filtered offcore classification (`OCR.*`). The `OCR` block is effectively a filter-programming table, not just raw event metadata.
