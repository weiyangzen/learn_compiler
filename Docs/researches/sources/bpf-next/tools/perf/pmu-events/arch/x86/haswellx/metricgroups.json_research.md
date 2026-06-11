# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/metricgroups.json

Source group: `group-004490-81e953d24213`
Grouped report: `Docs/researches/groups/group-004490-81e953d24213_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/metricgroups.json`
- Purpose: string-to-description map for metric group identifiers used by the Haswell-X metric catalog.
- Important symbols/config: keys include broad user-facing taxonomies (`Backend`, `Frontend`, `MemoryBW`, `Power`, `SoC`), Topdown levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and issue/category helper groups (`tma_issueBW`, `tma_mem_latency_group`, `tma_store_bound_group`).
- Dependencies: directly consumed by `MetricGroup` tags in `hsx-metrics.json`; descriptions are mostly lightweight labels rather than executable config.
- Integration role: provides the naming/organization layer for metric browsing, filtering, and help text in perf tooling.
- Risks: the namespace is intentionally redundant in places (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, `MemoryLat` and `Memory_Lat`), so consumers must not over-normalize keys; descriptions are terse and mostly point back to the Topdown spreadsheet rather than encoding semantics.
- Study notes: this file is best read as the controlled vocabulary for the metric taxonomy; it explains how semicolon-separated group tags in `hsx-metrics.json` are meant to be interpreted.
