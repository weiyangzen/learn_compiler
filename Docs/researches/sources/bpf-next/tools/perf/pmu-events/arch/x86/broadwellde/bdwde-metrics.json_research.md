# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/bdwde-metrics.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/bdwde-metrics.json`
- Purpose: defines Broadwell-DE derived perf metrics, mostly top-down microarchitecture analysis (TMA) formulas plus power, SMT, cache/memory, branch, and floating-point summaries.
- Important fields: `MetricName`, `MetricExpr`, `MetricGroup`, optional `MetricThreshold`, `MetricConstraint`, `MetricgroupNoGroup`, `ScaleUnit`, `PublicDescription`. Expressions use raw event names, pseudo-events like `msr@tsc@`, `duration_time`, `power@energy-pkg@`, and conditionals such as `if #SMT_on`.
- Key symbols/configuration: top-level TMA nodes (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`) feed deeper nodes (`tma_memory_bound`, `tma_core_bound`, `tma_branch_resteers`, `tma_fp_vector_*`, `tma_ports_utilized_*`). Several metrics require ungroupped scheduling via `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT`.
- Dependencies: heavily depends on event names defined in sibling JSONs such as `pipeline.json`, `cache.json`, `frontend.json`, `floating-point.json`, `memory.json`, and on metric-group names in `metricgroups.json`. Many formulas depend on other derived metrics, so ordering/graph resolution matters.
- Integration role: this is the semantic layer perf exposes to users; raw PMU events become higher-level diagnostics, thresholds, and study groupings for `perf stat`/metric reporting.
- Risks: formulas are architecture-specific heuristics, not direct hardware truths; some ratios can divide by low counts, some values can exceed 100% by design, SMT-sensitive formulas branch on `#SMT_on`, and accuracy depends on multiplexing and counter availability (`tma_info_system_mux` explicitly warns about this).
