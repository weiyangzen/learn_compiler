# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/memory.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/memory.json`
Defines Grand Ridge memory-retirement stall decomposition via `LD_HEAD.*`, memory-ordering clears, page-split events, and `OCR.*.L3_MISS` variants. It complements the cache file’s `OCR.*.ANY_RESPONSE`/hit events and is heavily consumed by `grr-metrics.json`; study carefully that `LD_HEAD.*` are stall-cycle attribution events at retirement, not counts of loads.
