# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/clx-metrics.json

Source group: `group-004474-c573a2200c41`
Grouped report: `Docs/researches/groups/group-004474-c573a2200c41_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/clx-metrics.json`

- Purpose: a large derived-metric catalog for Cascade Lake Xeon in perf, spanning simple rates (`cpi`, `cpu_operating_frequency`), power/uncore/IO/NUMA bandwidth, TSX, and a deep Intel Topdown/TMA hierarchy (`tma_*`).
- Important symbols/configuration: each entry is declarative, mainly `MetricName`, `MetricExpr`, optional `MetricGroup`, `ScaleUnit`, `MetricThreshold`, and descriptions. `MetricExpr` uses perf’s metric DSL features heavily: event references, escaped PMU selectors (`cha@...@`, `msr@...@`), pseudo-variables (`#SMT_on`, `#has_pmem`, `#num_packages`, `#SYSTEM_TSC_FREQ`), and functions/operators such as `if`, `min`, `max`, `has_event`, `source_count`.
- Dependencies: most formulas depend on base core, MSR, and uncore PMU events defined elsewhere in the x86 pmu-events tree, including front-end and FP events visible in this work item. Many TMA metrics are chained: higher-level nodes like `tma_backend_bound` feed lower-level estimates such as `tma_memory_bound`, `tma_l3_hit_latency`, `tma_bottleneck_*`.
- Integration role: this is the architecture-specific “semantic layer” that turns raw CLX PMU counts into user-facing perf metrics, grouping them into reporting domains like `Power`, `SoC`, `Frontend`, `MemoryTLB`, `TopdownL*`, `transaction`, and `smi`.
- Risks: formulas are extremely interdependent, so a missing or unsupported base event can invalidate multiple derived metrics; some expressions are hardware-feature-conditional (`#has_pmem`) but many others assume event availability. Long ratio chains are sensitive to multiplexing and zero denominators; some guards exist, but not uniformly. Several metrics are heuristic estimates rather than exact measurements, especially `tma_*` stall attribution.
- Study notes: read this file in layers. First isolate “leaf” infrastructure metrics (`tma_info_*`, bandwidth, CPI, residency), then L1/L2/L3/TLB nodes, then bottleneck rollups. The `MetricGroup` tags encode intended navigation paths in perf’s Topdown views.
