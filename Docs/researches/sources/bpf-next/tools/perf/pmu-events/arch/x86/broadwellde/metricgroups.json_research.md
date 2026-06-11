# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/metricgroups.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/metricgroups.json`
- Purpose: central registry of metric-group names to human-readable descriptions.
- Important fields: JSON object keys are group identifiers referenced by `MetricGroup` strings in `bdwde-metrics.json`; values explain the grouping intent.
- Key symbols/configuration: includes broad taxonomies (`Backend`, `Frontend`, `Power`, `Mem`, `SoC`), TMA hierarchy groups (`TopdownL1`-`TopdownL6`, `tma_L1_group`-`tma_L6_group`), and issue/category-specific groups (`tma_issueBW`, `tma_fp_arith_group`, `tma_memory_bound_group`, etc.).
- Dependencies: directly matched by semicolon-delimited `MetricGroup` memberships in the metrics file.
- Integration role: gives perf a stable vocabulary for filtering, organizing, and presenting the large derived-metric set.
- Risks: naming is not fully normalized (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`), so consumers must treat group IDs literally rather than semantically deduplicating.
