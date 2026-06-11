# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/memory.json

Source group: `group-004507-8b4c81d46e1c`
Grouped report: `Docs/researches/groups/group-004507-8b4c81d46e1c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/memory.json`

Purpose: raw Lunar Lake memory-side PMU events for load-head stall attribution, machine clears, sampled load/store latency triggers, misaligned/page-split accesses, offcore response filters, and outstanding L3-miss demand-read tracking.

Important symbols/configuration:
- `LD_HEAD.*` on `cpu_atom` partitions oldest-load stall cycles into `L1_MISS`, `WCB_FULL`, `ST_ADDR`, `ST_DATA`, `PGWALK`, `OTHER`, plus `_AT_RET` variants that also stall retirement.
- `MACHINE_CLEARS.MEMORY_ORDERING` exists for both `cpu_atom` and `cpu_core`; atom also has `MACHINE_CLEARS.MEMORY_ORDERING_FAST`.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` uses `Data_LA: 1` plus `MSRIndex 0x3F6`/`MSRValue` thresholds, showing PEBS-style latency sampling thresholds from 4 to 2048 cycles.
- Offcore response events (`OCR.*`) rely on `MSRIndex: 0x1a6,0x1a7` with filter `MSRValue`s; there are both `cpu_atom` and `cpu_core` variants.
- `OFFCORE_REQUESTS_OUTSTANDING.*` adds occupancy-style counters for L3-miss demand data reads.

Dependencies and integration role:
- Supplies core memory/TLB/load-latency primitives used by higher-level metrics in `lnl-metrics.json`, especially the atom memory-bound and ifetch/load/store/TLB breakdowns.
- Encodes PMU programming details that perf cannot infer from the event name alone, especially for offcore filters and PEBS latency thresholds.

Risks:
- Same event names can map to different encodings by unit (`cpu_atom` vs `cpu_core`), especially for `OCR.*` and `MACHINE_CLEARS.MEMORY_ORDERING`.
- Offcore-filter correctness depends on exact `MSRValue`; any parser or generator bug changes semantics completely.
- Thresholded latency events are cumulative-style trigger points, so comparing adjacent thresholds requires care.
- `LD_HEAD.*` descriptions imply overlapping stall causes in aggregate families (`ANY`, `ANY_AT_RET`, `L1_BOUND_AT_RET`), not mutually exclusive buckets.

Study notes:
- This file mixes two measurement styles: direct stall-cycle attribution (`LD_HEAD.*`, outstanding requests) and sampled/filtered request tracking (`MEM_TRANS_RETIRED.*`, `OCR.*`).
- `LD_HEAD.*_AT_RET` is especially important for metrics that want retirement-visible memory delay rather than just in-flight load delay.
- The offcore section distinguishes demand code, demand data, and RFO paths, plus whether the request was merely DRAM-served or explicitly an L3 miss.
