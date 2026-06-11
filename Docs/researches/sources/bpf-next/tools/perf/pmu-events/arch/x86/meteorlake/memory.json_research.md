# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/memory.json

Source group: `group-004509-dd62731429f6`
Grouped report: `Docs/researches/groups/group-004509-dd62731429f6_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/memory.json`
**Purpose:** Memory-side PMU event table for Meteor Lake, spanning cache-miss stall attribution, retired-load latency sampling, misalignment/page-split detection, machine clears, and offcore-response filtering.

**Important symbols/configuration:** Core schema is the same, but this file heavily uses special hardware programming fields. `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` entries require `Data_LA: "1"` plus `MSRIndex 0x3F6`/threshold `MSRValue`; they are PEBS-style sampled latency triggers, not plain architectural counts. `OCR.*` entries use offcore-response MSRs `0x1a6,0x1a7` with large filter bitmasks in `MSRValue`, and some `cpu_core` variants use `EventCode "0x2A,0x2B"` while `cpu_atom` uses `0xB7`. Other major families are `CYCLE_ACTIVITY.*`, `MEMORY_ACTIVITY.*`, `LD_HEAD.*`, `MISALIGN_MEM_REF.*`, `OFFCORE_REQUESTS.*`, and `OFFCORE_REQUESTS_OUTSTANDING.*`.

**Dependencies/integration role:** These descriptors feed `perf`’s memory-bound analysis and any tooling that relies on precise load/store sampling or offcore-response classification. They are likely referenced by metric formulas via exact event names, especially for topdown memory-latency and L1/L2/L3/DRAM-bound breakdowns.

**Risks:** Name collisions across units recur here too (`MACHINE_CLEARS.MEMORY_ORDERING`, `OCR.DEMAND_DATA_RD.*`, `OCR.DEMAND_RFO.L3_MISS`). Offcore events are opaque without decoding the MSR filter masks, so maintenance mistakes are hard to spot by inspection. The latency-triggered `MEM_TRANS_RETIRED.*` events are random-sampled thresholds, so they should not be interpreted like exhaustive counts. Counter restrictions are meaningful: load-latency events only allow counters `1..7`, while `STORE_SAMPLE` is pinned to counter `0`.

**Study notes:** The file naturally splits into three mechanisms: stall counters (`CYCLE_ACTIVITY`, `MEMORY_ACTIVITY`, `LD_HEAD`), sampled latency triggers (`MEM_TRANS_RETIRED.*`), and offcore filters (`OCR.*`, `OFFCORE_REQUESTS*`). That separation is useful when tracing how `perf` combines raw events into “memory bound” narratives.
