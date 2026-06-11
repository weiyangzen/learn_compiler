# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/metricgroups.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/metricgroups.json`
- Purpose: mapping of metric-group identifiers to human-readable descriptions for Ice Lake’s derived metrics.
- Important symbols/configuration: top-down hierarchy labels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), broad domains (`Frontend`, `Backend`, `Mem`, `Power`, `SMT`), and many contributor/issue groups such as `tma_fetch_latency_group`, `tma_issueBW`, and `tma_store_bound_group`.
- Dependencies: `icl-metrics.json` emits semicolon-separated group tokens that are expected to resolve here for presentation and filtering.
- Integration role: purely organizational metadata, but essential for keeping hundreds of metrics navigable in perf UIs and reports.
- Risks: naming is intentionally redundant in places (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`), so downstream code must treat keys as exact identifiers, not normalize them casually.
- Study notes: the `tma_*_group` naming convention mirrors the metric tree; the `tma_issue*` keys appear to tag cross-cutting tuning themes rather than strict hierarchy levels.
