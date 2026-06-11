# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/adln-metrics.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/adln-metrics.json`
Defines derived metrics for Alder Lake-N style topdown, power, SMI, memory, branch, and utilization analysis. Core symbols are `MetricExpr`, `MetricName`, `MetricGroup`, `MetricThreshold`, `DefaultMetricgroupName`, and `ScaleUnit`; many expressions depend on raw events from sibling JSON files such as `TOPDOWN_*`, `CPU_CLK_UNHALTED.*`, `LD_HEAD.*`, `MEM_BOUND_STALLS.*`, `MEM_UOPS_RETIRED.*`, `BR_*`, and `UOPS_RETIRED.*`. Integration role is to expose ready-to-use perf metrics layered on top of raw PMU events and grouped via names from `metricgroups.json`. Risks: heavy cross-file dependency means renaming a raw event breaks formulas, several ratios assume nonzero denominators, and the fixed `5 * CPU_CLK_UNHALTED.CORE` slot width is architecture-specific. Study notes: the file mixes topdown L1/L2/L3 breakdowns with “info” ratios, so separate structural bottleneck metrics from descriptive workload-characterization metrics.
