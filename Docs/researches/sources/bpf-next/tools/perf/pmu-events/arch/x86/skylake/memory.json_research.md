# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/memory.json

Source group: `group-004524-aa90c33155b9`
Grouped report: `Docs/researches/groups/group-004524-aa90c33155b9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/memory.json`
- Purpose: specialized memory/transactional-memory catalog focused on latency thresholds, offcore L3/DRAM response filters, and TSX/HLE/RTM behavior.
- Important symbols/configuration: includes `CYCLE_ACTIVITY.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` with `MSRIndex 0x3F6` threshold values, `OFFCORE_REQUESTS*`/`OFFCORE_RESPONSE.*` miss-source refinements, `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.
- Dependencies: relies on generic counters, PEBS/Data_LA for latency-threshold load sampling, and the same offcore-response MSR machinery seen in `cache.json`. TSX-related events depend on hardware transactional memory support being present and enabled.
- Integration role: augments the broader cache catalog with memory-latency and memory-source detail, especially L3-miss and local-DRAM/non-DRAM breakdowns. It is also the repository’s visible TSX abort/commit observability source.
- Risks: overlap with `cache.json` is substantial for offcore-response namespaces, so consumers must know which file contributes which subset. Latency-threshold events are sampled/thresholded rather than exact histograms, and TSX event names distinguish cause buckets that may still be non-exclusive at the user-analysis level.
- Study notes: separate this file into two conceptual halves: memory-latency attribution (`MEM_TRANS_RETIRED`, `OFFCORE_RESPONSE.*L3_MISS*`) and transactional-memory diagnostics (`HLE_*`, `RTM_*`, `TX_*`). The former is about source attribution; the latter is about abort taxonomy.
