# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/mtl-metrics.json

Source group: `group-004510-8036d1f8b28c`
Grouped report: `Docs/researches/groups/group-004510-8036d1f8b28c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/mtl-metrics.json`
Purpose: a large Meteor Lake metric catalog for `perf`, defining derived PMU metrics rather than raw events. It covers simple power/SMI observability, `cpu_atom` topdown-style metrics, and a much larger `cpu_core` hierarchy spanning Topdown L1-L6, memory, frontend, backend, ports, FP/int mix, SMT, power, and uncore/system summaries.

Important symbols/configuration: each entry is keyed by `MetricName`, `MetricExpr`, `MetricGroup`, and usually `Unit`; many also carry `BriefDescription`, `PublicDescription`, `ScaleUnit`, `MetricThreshold`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, or `MetricConstraint`. The file has two distinct expression families:
- `cpu_atom` metrics normalize raw events such as `TOPDOWN_FE_BOUND.*` and `CPU_CLK_UNHALTED.CORE` with a `6 * ...` denominator, plus helper/info metrics like `tma_info_core_ipc`, cache/TLB breakdowns, and power/utilization.
- `cpu_core` metrics build a richer dependency graph from pseudo-events like `topdown-fe-bound` and from previously defined metric names (`tma_frontend_bound`, `tma_memory_bound`, `tma_bottleneck_*`, `tma_info_*`), plus uncore/MSR sources like `UNC_CLOCK.SOCKET`, `power@energy-pkg@`, and `msr@tsc@`.
There are also direct package/core residency metrics (`C1/C6/C7/C10_*`) and SMI metrics (`smi_cycles`, `smi_num`).

Dependencies/integration role: `MetricExpr` depends on raw PMU event names, MSR counters, uncore counters, special runtime variables (`duration_time`, `#SMT_on`, `#num_cpus_online`, `#num_dies`), and on other derived metric names declared in the same file. `MetricGroup` and thresholds clearly shape how `perf` can present, group, and flag these metrics for Meteor Lake. The `Unit` field is critical because the file mixes `cpu_atom`, `cpu_core`, and a small `cpu_core`/SoC view, so the consumer must bind expressions to the correct PMU domain.

Risks/study notes: the main complexity is the deep metric dependency graph and heavy reuse of ratios. Many formulas divide by retired counts, branch counts, miss counts, or sibling metric sums without explicit zero guards; a consumer must rely on parser/runtime handling to avoid bad values. A few formulas do include guards (`if ... else`, `max`, `min`), which signals known edge cases. Mixed-domain naming reuse is another hazard: names like `tma_backend_bound` exist separately for `cpu_atom` and `cpu_core`, so study should track the `Unit` field alongside the expression. For review, it is useful to read this file in layers: base observability (power/SMI), `cpu_atom` topdown/info metrics, then `cpu_core` L1 categories, then progressively deeper L2-L6 breakdowns and `tma_info_*` helper metrics.
