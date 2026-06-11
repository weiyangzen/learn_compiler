# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/nest_metrics.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/nest_metrics.json`
Purpose: a separate metric layer for Power9 nest/IMC/hv_24x7 style counters rather than core PMU events. It models chip/core bandwidth and frequency metrics using alternate event syntaxes such as `hv_24x7@...@` and `nest_mcs01_imc@...@`.

Important symbols/configuration: key fields are `MetricExpr`, `MetricName`, optional `MetricGroup`, `ScaleUnit`, and `AggregationMode`. The formulas aggregate memory-controller read/write dispatch counters and powerbus cycles; visible modes are `PerChip` and `PerCore`.

Integration role: this extends the perf metric system beyond per-core PMU counters into nest and memory-controller observability. It likely coexists with the core `metrics.json` layer, but uses different providers/namespaces and explicit unit scaling.

Risks: metric expressions embed escaped selector syntax and provider-specific names, so parser correctness is critical. Aggregation behavior differs per metric, and unit scales vary (`MB`, `MiB`, `GHz`, `MHz`), so consumers must not assume uniform dimensions.

Study notes: this file is best understood as “platform bandwidth/frequency metrics” rather than instruction-level performance analysis. The repeated MCS01/MCS23 patterns show how total chip bandwidth is composed from controller-port subcounters.
