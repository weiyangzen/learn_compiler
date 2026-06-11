# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/nest_metrics.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/nest_metrics.json`
- Purpose: derived POWER10 nest / uncore metric catalog, focused on PowerBus pumps, XLINK/ALINK utilization, PCI bandwidth, and memory-controller bandwidth.
- Important symbols/config: each entry has `MetricName`, `MetricExpr`, `ScaleUnit`, and `AggregationMode: "PerChip"`. Expressions use `hv_24x7@...\,chip\=?@` syntax, so the file targets the hypervisor 24x7 PMU namespace rather than core PMCs.
- Dependencies: depends on hv_24x7 nest events such as `PM_PB_*`, `PM_XLINK*`, `PM_ALINK*`, `PM_MCS_*`, `PM_PCI*`, and `PM_PAU_CYC`. Escaped commas and `chip=?` placeholders are part of the event selector format.
- Integration role: provides per-chip utilization/bandwidth rollups that complement core metrics; this is the uncore view a `perf` user would query for interconnect or memory-system saturation.
- Risks: denominator handling is inconsistent. Some ratios use `1 + denominator` guards, while others divide directly and can hit zero. Several `ScaleUnit` values are opaque constants (`4`, `1.063%`, `2.56e-7GHz`) that encode conversion factors rather than plain units, so misinterpretation is easy.
- Study notes: the file is mostly templated repetition by lane pair (`P01`, `P23`) and by link index (`XLINK0..7`, `ALINK0..7`). `Memory_RD_BW_Chip` and `Memory_WR_BW_Chip` are the main aggregate bandwidth summaries.
