# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/metricgroups.json

Source group: `group-004486-b9e9f57a598c`
Grouped report: `Docs/researches/groups/group-004486-b9e9f57a598c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/metricgroups.json`
- Purpose: string-to-description map for metric group names used by Granite Rapids metrics, especially the TMA hierarchy and issue/bottleneck taxonomy.
- Important symbols/configuration: keys include broad domains (`Frontend`, `Backend`, `Mem`, `Power`, `SoC`), TMA levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many contributor groups like `tma_fetch_latency_group`, `tma_memory_bound_group`, `tma_issueFB`, `tma_issueTLB`.
- Dependencies/integration: `gnr-metrics.json` emits semicolon-separated `MetricGroup` strings that rely on these keys for display/help text. This file does not define formulas; it normalizes group vocabulary for tooling and UI.
- Risks/study notes: it is purely metadata, but naming consistency matters. There are intentionally similar keys (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`) that consumers must preserve exactly. Study it as the legend for interpreting `MetricGroup` tags in `gnr-metrics.json`, not as executable logic.
