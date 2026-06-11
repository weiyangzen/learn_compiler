# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/metricgroups.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/metricgroups.json`
Purpose: Registry of metric-group names to brief descriptions, mostly for TMA and topical grouping labels.

Important symbols/configuration:
- Defines broad topical labels such as `Backend`, `Frontend`, `MemoryBW`, `Power`, `SoC`, `Summary`, `SMT`.
- Defines TMA hierarchy labels `TopdownL1` through `TopdownL6` and mirrored `tma_L*_group`.
- Defines contributor-group labels like `tma_backend_bound_group`, `tma_fetch_latency_group`, `tma_ports_utilization_group`.
- Defines issue-oriented tags like `tma_issueBW`, `tma_issueTLB`, `tma_issueMC`, `tma_issueSyncxn`.

Dependencies:
- `bdx-metrics.json` references these group keys extensively in `MetricGroup` and `MetricgroupNoGroup`.

Integration role:
- Gives stable taxonomy for browsing/filtering metrics and for organizing TMA drilldowns in tooling or reports.
- Separates semantic grouping from metric formula definitions.

Risks:
- This is descriptive metadata only; mismatches between group names here and group strings in metrics would degrade discoverability rather than counting.
- Near-duplicate labels exist (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`), which can fragment consumers if they assume normalization.

Study notes:
- Useful as the index for understanding the huge `bdx-metrics.json` namespace.
- The duplicate/variant naming is worth watching if building automated group consumers.
