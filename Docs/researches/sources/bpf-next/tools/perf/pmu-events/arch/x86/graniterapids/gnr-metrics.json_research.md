# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/gnr-metrics.json

Source group: `group-004486-b9e9f57a598c`
Grouped report: `Docs/researches/groups/group-004486-b9e9f57a598c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/gnr-metrics.json`
- Purpose: derived metric library for Granite Rapids, combining core, uncore, MSR, power, cstate, IO, NUMA, and top-down microarchitecture analysis formulas into user-facing `perf` metrics.
- Important symbols/configuration: each metric declares `MetricName`, `MetricExpr`, and often `MetricGroup`, `ScaleUnit`, `MetricThreshold`, `DefaultMetricgroupName`, or `MetricConstraint`. Expressions use event names from `frontend.json`/`memory.json`, uncore events, pseudo-variables (`duration_time`, `#num_packages`, `#SMT_on`, `#has_pmem`), and escaped raw-event selectors like `cpu@...@`.
- Integration role: this is the semantic layer above raw PMU events. It organizes simple counters (`cpi`, `memory_bandwidth_total`, `io_bandwidth_read`) and a large TMA hierarchy (`tma_frontend_bound`, `tma_backend_bound`, `tma_fetch_latency`, `tma_memory_bound`, many `tma_info_*` helpers) into grouped reports. `metricgroups.json` supplies the labels used in `MetricGroup`.
- Dependencies: frontend-derived metrics depend on `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE_*`, `IDQ.*`, `FRONTEND_RETIRED.*`; memory metrics depend on `MEMORY_ACTIVITY.*`, `OCR.*`, `OFFCORE_REQUESTS*`, `DTLB_*`, `ITLB_*`, `MEM_LOAD_*`, `MEM_INST_*`, and numerous uncore PMUs. The file also cross-references its own metric names extensively, so order-independent name resolution is assumed by the consumer.
- Risks/study notes: formulas are dense and sometimes intentionally approximate; many have potential divide-by-zero or low-signal instability (`/ INST_RETIRED.ANY`, `/ BR_MISP_RETIRED.*`, `/ event count`). Conditional expressions (`if #has_pmem > 0 else 0`) show hardware feature gating. Best study path is: top-level TMA metrics, then `tma_info_*` helper metrics, then bottleneck apportionment formulas that redistribute frontend/backend cost into named causes.
