# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/cache.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/cache.json`
Provides Alder Lake-N cache/memory-hierarchy raw events, from L2/LLC access counts to memory-bound stall cycles and OCR offcore-response filters. Important symbols include `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, `MEM_BOUND_STALLS.*`, `MEM_LOAD_UOPS_RETIRED*`, `MEM_SCHEDULER_BLOCK.*`, `MEM_UOPS_RETIRED.*`, and many `OCR.*` events parameterized by `MSRIndex`/`MSRValue`; `Data_LA` marks load-address aware events and some latency events require PEBS plus threshold MSR programming (`MSRIndex 0x3F6`). It underpins metrics in `adln-metrics.json`, especially load-miss, ifetch, scheduler, and memory-mix formulas. Risks: OCR events are filter-programmed rather than simple event+umask pairs, PEBS-only latency thresholds are easy to misuse, and some event names overlap conceptually with other files (`MEM_BOUND_STALLS`, `MEM_UOPS_RETIRED.STLB_MISS*`). Study notes: separate simple core-local cache counters from offcore-response encodings, because the latter are closer to ABI/tooling-sensitive hardware filter definitions.
