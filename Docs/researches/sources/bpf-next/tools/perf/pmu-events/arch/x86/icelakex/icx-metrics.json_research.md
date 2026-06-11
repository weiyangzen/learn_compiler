# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/icx-metrics.json

Source group: `group-004495-fc96dd4e961f`
Grouped report: `Docs/researches/groups/group-004495-fc96dd4e961f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/icx-metrics.json`
- Purpose: large `perf` metric catalog for Ice Lake Xeon (`icelakex`), defining derived user-facing metrics from raw PMU/MSR/uncore events. It mixes simple ratios (`cpi`, `cpu_operating_frequency`) with a deep Top-down Microarchitecture Analysis hierarchy (`tma_*`).
- Important symbols/configuration:
  - Core schema fields are `MetricName`, `MetricExpr`, `BriefDescription`, optional `PublicDescription`, `MetricGroup`, `MetricThreshold`, `ScaleUnit`, `MetricConstraint`, `DefaultMetricgroupName`, and `MetricgroupNoGroup`.
  - Metric families visible here:
    - Power/state/utilization: `C1_Core_Residency`, `cpu_utilization`, `smi_*`, `tma_info_system_power_*`.
    - Memory/IO/NUMA/uncore: `memory_bandwidth_*`, `pmem_memory_bandwidth_*`, `io_bandwidth_*`, `numa_reads_*`, `uncore_frequency`, `upi_data_*`.
    - TLB/cache/latency: `dtlb_*`, `itlb_*`, `l1d_*`, `l2_*`, `llc_*`.
    - TMA roots and descendants: `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`, then many `tma_*` submetrics through level 6.
    - Transaction metrics: `tsx_*`.
  - Expressions use both raw events and helper syntax such as `#num_packages`, `#num_dies`, `#SMT_on`, `#has_pmem`, `duration_time`, `source_count(...)`, `has_event(...)`, `msr@...@`, `power@...@`, and references to other derived metrics by `MetricName`.
- Dependencies:
  - Directly depends on raw PMU/offcore/uncore event names defined elsewhere, including events from `memory.json` and `other.json` such as `OCR.*`, `OFFCORE_REQUESTS*`, `CORE_POWER.*`, `RTM_RETIRED.*`, `TX_MEM.*`.
  - Strong internal dependency graph: many `tma_*` metrics are composed from other `tma_*` metrics, so naming stability matters.
  - Group labels align with `metricgroups.json`.
- Integration role: this is the high-level semantics layer `perf stat` exposes to users. Raw architecture events feed these expressions; metric groups and thresholds drive organized reporting and bottleneck hinting.
- Risks:
  - Heavy use of division and chained ratios makes zero-denominator handling important; some metrics guard with `if ... else 0`, many do not visibly guard.
  - Scope mixing is easy to misread: some metrics are per-thread, some per-core, socket, die, or package.
  - Architecture- and feature-conditional formulas (`#has_pmem`, `#SMT_on`, offcore/uncore counters) can silently degrade portability.
  - The TMA graph is very large; typos or renamed source events can break many downstream metrics.
  - `MetricConstraint: "NO_GROUP_EVENTS"` signals collection constraints and potential multiplexing sensitivity.
- Study notes:
  - Read this top-down: start with `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`, then descend by referenced child metrics.
  - Separate “source” metrics from “helper/info” metrics; `tma_info_*` often normalize clocks, IPC, bandwidth, or latency for reuse.
  - For memory/NUMA analysis, map `OCR.*`, `OFFCORE_REQUESTS*`, `UNC_CHA_*`, `UNC_M_*`, and `MEM_LOAD_*` back to their raw event definitions before trusting formulas.
