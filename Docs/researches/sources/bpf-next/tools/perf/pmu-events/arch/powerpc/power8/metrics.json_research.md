# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/metrics.json

Source group: `group-004453-574b84ab7389`
Grouped report: `Docs/researches/groups/group-004453-574b84ab7389_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/metrics.json`
- Purpose: derived Power8 `perf` metric catalog. Each object names a computed metric over raw PMU events, mostly ratios, percentages, CPI components, locality breakdowns, and marked-latency estimates.
- Important symbols/configuration: schema is `MetricName`, `MetricExpr`, optional `BriefDescription`, optional `MetricGroup`. Visible families include `branch_prediction`, `bus_stats`, `cpi_breakdown`, `general`, `instruction_mix`, `latency`, `memory`, `lsu_rejects`, `translation`, and reload-source breakdowns for data, instruction, and PTEG traffic.
- Dependencies: expressions depend on raw `PM_*` events defined in sibling Power8 event tables, especially `pipeline.json` for base counters like `PM_RUN_CYC`, `PM_RUN_INST_CMPL`, `PM_CYC`, `PM_CMPLU_STALL*`, and `other.json` for branch, cache-source, marked, pump, and translation events such as `PM_BR_*`, `PM_DATA_FROM_*`, `PM_INST_FROM_*`, `PM_MRK_*`, `PM_L2_*`.
- Integration role: this is the user-facing aggregation layer above raw event encodings. It turns architecture-specific counters into stable higher-level metrics that `perf` can present without users hand-writing formulas.
- Risks: heavy denominator use means many metrics can be undefined when the base event is zero; the file has visible copy/paste drift and naming inconsistencies, so consumers need validation rather than blind trust. Examples visible in the prompt: `group_size` and `inst_per_group` are identical; `l2_st_miss_rate_percent` reuses `PM_ST_MISS_L1`; `bkill_ratio_percent` is a latency expression, not a percent; `custom_secs` is raw `PM_RUN_CYC`; several entries omit `BriefDescription`; some descriptions/denominators look mismatched with neighboring formulas.
- Study notes: read this file by metric family, then trace each symbol back to the raw-event tables. The marked-event formulas are especially important because they combine count and cycle events into latency estimates, while the CPI section shows how the repository decomposes total runtime into mutually related stall buckets.
