# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/cache.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/cache.json`
Purpose: Raw cache/offcore/load-source event definitions for BroadwellX core PMU and special offcore MSR-programmed events.

Important symbols/configuration:
- Standard cache events: `L1D.REPLACEMENT`, `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LONGEST_LAT_CACHE.*`.
- Load-source PEBS events: `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.*`.
- Offcore queue pressure/latency signals: `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_BUFFER.SQ_FULL`, `OFFCORE_REQUESTS_OUTSTANDING.*`.
- `OFFCORE_RESPONSE...` entries are special: `EventCode` is `0xB7, 0xBB` and actual filter semantics come from `MSRIndex`/`MSRValue`.
- Some events carry `AnyThread`, `CounterMask`, `EdgeDetect`, `Data_LA`, `PEBS`, and `Errata`.

Dependencies:
- TMA and derived metrics in `bdx-metrics.json` use many of these exact names.
- Offcore response variants are prerequisites for NUMA, cache-snoop, false-sharing, and memory-latency metrics.

Integration role:
- Supplies the architectural cache hierarchy vocabulary that higher-level metrics consume.
- Encodes both ordinary programmable events and Broadwell-specific offcore filter encodings needed for precise LLC/local/remote traffic accounting.

Risks:
- Multiple entries carry errata (`BDM100`, `BDE70`, `BDM35`, `BDM76`), so downstream metrics can be skewed.
- PEBS/Data_LA-only events imply stricter sampling/collection requirements.
- `OFFCORE_RESPONSE` programming is fragile: wrong MSR pair or incompatible grouping can invalidate counts.
- `Counter` restrictions matter; some events are only valid on counter 2 or 3.

Study notes:
- Distinguish three layers: L1/L2 structural events, retired load source attribution, and offcore-response MSR-filtered events.
- `MEM_LOAD_UOPS_*` and `OFFCORE_RESPONSE.*` are the main building blocks for NUMA and coherence metrics in `bdx-metrics.json`.
