# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/memory.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/memory.json`
- Purpose: memory-latency and DRAM-facing event catalog, mixing machine clears, precise retired-load latency thresholds, misalignment, DRAM offcore responses, and LLC-miss page-walk visibility.
- Important symbols/config: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` all use `Counter: "3"`, `PEBS: "2"`, and latency-threshold MSR `0x3F6`; `OFFCORE_RESPONSE.*.LLC_MISS.DRAM` entries use `MSRIndex 0x1a6,0x1a7`.
- Dependencies/integration: depends on PEBS support and offcore response filter programming; derived metrics such as `tma_dram_bound`, `tma_mem_bandwidth`, and `tma_mem_latency` consume related symbols.
- Risks/study notes: the latency events are special-programming cases and only valid on PMC3, making them easy to oversubscribe. The offcore DRAM subset overlaps conceptually with broader cache/offcore files, so use exact event names rather than category intuition.
