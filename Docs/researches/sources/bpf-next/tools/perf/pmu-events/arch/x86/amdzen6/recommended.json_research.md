# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/recommended.json

Source group: `group-004462-2dcdbd6156c0`
Grouped report: `Docs/researches/groups/group-004462-2dcdbd6156c0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/recommended.json`
Purpose: curated Zen 6 metric catalog for `perf`, expressed as JSON formulas over AMD PMU events. It defines user-facing derived metrics rather than raw events, grouped mainly around branch prediction, cache/TLB behavior, decoder activity, and memory-controller bandwidth/utilization.

Important symbols/configuration: each object uses `MetricName`, `BriefDescription`, `MetricExpr`, optional `MetricGroup`, `ScaleUnit`, and occasionally `PerPkg`. Expressions depend on perf’s metric DSL, including helpers like `d_ratio(...)`, synthetic terms like `instructions` and `duration_time`, and many raw event aliases such as `l2_request_g1.*`, `ls_any_fills_from_sys.*`, `l3_xi_sampled_latency*`, `umc_*`. `PerPkg: "1"` marks socket/package-scoped UMC metrics, which is important because most other metrics are per-core/per-thread style ratios.

Dependencies/integration role: this file is only meaningful alongside the Zen 6 raw event tables and perf’s metric parser. The metric names become the recommended derived counters that `perf stat`/metric listing can expose for AMD Zen 6; the event alias spelling must match the architecture PMU event JSON elsewhere in the tree.

Risks: many expressions divide by counters that may be zero (`instructions`, sampled latency request counts, `umc_mem_clk`), so correctness depends on perf’s safe-evaluation behavior. Some units are easy to misread: latency metrics multiply sampled values by `10` but report `ScaleUnit: "1ns"`, implying a hidden conversion convention rather than raw cycles. Several metrics omit `MetricGroup`, so discoverability may differ from grouped metrics. Hardware-prefetch and NUMA/CCX metrics are highly topology-sensitive and can be misleading if the underlying PMU events change semantics across steppings.

Study notes: the file is structurally simple but semantically dense. A useful reading pass is by subsystem: branch mispredict rate; L1/L2/L3 access-hit-miss ladders; NUMA/CCX fill provenance; ITLB/DTLB miss and flush rates; macro-op counters; then package-level UMC bandwidth and CAS/ACT/PRECHARGE rates.
