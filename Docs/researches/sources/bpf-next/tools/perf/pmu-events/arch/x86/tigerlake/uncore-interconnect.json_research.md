# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-interconnect.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/uncore-interconnect.json`

- Purpose: raw Tiger Lake uncore ARB/interconnect event definitions used to observe request allocation and occupancy around coherent traffic and memory-controller-facing arbitration.
- Important schema fields: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, plus `Experimental` and `Deprecated`.
- Important symbols/configuration:
  - Unit is consistently `ARB`; counters are mostly `0` or `0,1`.
  - Occupancy events use `EventCode 0x80/0x85`; request-count events use `0x81/0x84`.
  - Aliases are explicit: `UNC_ARB_REQ_TRK_*` and `UNC_ARB_TRK_*` pairs expose the same underlying signal under different names.
  - `PerPkg: "1"` marks package-scoped counting, which matches later use by system/SoC metrics.
- Dependencies/integration:
  - These raw events feed higher-level Tiger Lake metrics such as DRAM bandwidth, outstanding read latency, and synchronization heuristics in `tgl-metrics.json`.
  - The event names appear directly inside metric expressions, so naming stability is ABI-relevant for perf metric lookup.
- Risks:
  - Deprecated entries remain present; tools must prefer the replacement names to avoid stale aliases.
  - `Experimental: "1"` flags weaker stability expectations.
  - Occupancy vs request-count semantics are easy to confuse; they are not interchangeable in derived latency/bandwidth formulas.
- Study notes:
  - `*_REQUESTS.*` are allocation counts; `*_OCCUPANCY.*` are per-cycle occupancy accumulators.
  - The file is small but central because Tiger Lake system-memory metrics reuse these names directly.
