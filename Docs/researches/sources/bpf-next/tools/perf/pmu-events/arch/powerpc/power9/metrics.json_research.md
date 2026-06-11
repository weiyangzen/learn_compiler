# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/metrics.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/metrics.json`
Purpose: the derived-metric layer for Power9 perf events. It defines named formulas (`MetricExpr`) grouped by domain (`MetricGroup`) for branch prediction, CPI breakdown, cache reload locality, translation, latency, prefetch, L2 stats, and general throughput.

Important symbols/configuration: core schema fields are `MetricExpr`, `MetricName`, optional `BriefDescription`, and optional `MetricGroup`. The formulas depend heavily on event names defined across all other Power9 JSON files, and also on previously defined metric names (`dmiss_l2l3_stall_cpi`, `fxu_stall_cpi`, etc.), so ordering and name stability matter.

Integration role: this is the semantic bridge from raw counters to user-facing analysis. It converts event families into rates, ratios, locality percentages, CPI stacks, and latency estimates, including formulas that combine non-marked frequency counters with marked latency counters.

Risks: many expressions can divide by zero; some formulas reuse derived metric names, so broken dependency resolution would cascade; there are visible naming/description inconsistencies such as repeated descriptions, typo variants (`dmand`), and at least one tautological metric (`PM_LSU_DERAT_MISS / PM_LSU_DERAT_MISS` for `derat_miss_ratio`). Several formulas implicitly assume the referenced marked count is nonzero before dividing the corresponding marked-cycle total.

Study notes: the file breaks cleanly into three analytic styles: CPI decomposition, locality percentages, and latency estimation. For understanding the repository subset, this is the highest-value file because it reveals which raw counters are considered composable and meaningful.
