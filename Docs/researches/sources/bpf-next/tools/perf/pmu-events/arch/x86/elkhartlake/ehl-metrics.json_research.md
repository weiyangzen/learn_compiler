# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/ehl-metrics.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/ehl-metrics.json`
- Purpose: derived metric definitions for Elkhart Lake, expressed as formulas over PMU events and MSRs.
- Important symbols/configuration: each entry has `MetricName`, `MetricExpr`, and `BriefDescription`. Metrics include `IPC`, `CPI`, `CLKS`, branch-efficiency ratios, bandwidth (`L3_Cache_Fill_BW`), utilization, average frequency, and kernel-cycle share.
- Dependencies/integration: formulas depend directly on events such as `INST_RETIRED.ANY`, `cycles`, `BR_MISP_RETIRED.ALL_BRANCHES`, `BR_INST_RETIRED.ALL_BRANCHES`, `LONGEST_LAT_CACHE.MISS`, and `CPU_CLK_UNHALTED.REF_TSC`, plus `msr@tsc@`.
- Risks: expressions assume those base events exist and are named exactly as referenced. Division-based metrics can become undefined or noisy when denominators are zero or heavily multiplexed.
- Study notes: this file is the clearest bridge from raw PMU events to user-facing analysis. It also shows which event names are considered stable enough to be metric building blocks.
