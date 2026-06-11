# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/srf-metrics.json

Source group: `group-004522-de64e0416831`
Grouped report: `Docs/researches/groups/group-004522-de64e0416831_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/srf-metrics.json`
Purpose: architecture-specific derived metric catalog for Sierra Forest in `perf`, layering human-facing names and units on top of raw core, MSR, and uncore PMU events.

Important symbols/configuration:
- Core schema fields are `MetricName`, `MetricExpr`, `BriefDescription`, optional `MetricGroup`, `MetricThreshold`, `PublicDescription`, and `ScaleUnit`.
- The file mixes simple ratios (`cpi`, `loads_retired_per_instr`) with more structured topdown metrics (`tma_*`), power/c-state metrics, TLB/cache metrics, NUMA locality ratios, bandwidth metrics, and latency formulas.
- Expressions rely on perf metric syntax features beyond plain event names: `msr@...@`, `pcu_0@...@`, `#num_packages`, `#SYSTEM_TSC_FREQ`, `duration_time`, `source_count(...)`, and inline conditionals like `a if cond else 0`.
- Several topdown metrics are defined in terms of other metrics from the same file, creating an internal dependency graph: for example `tma_resource_bound = tma_backend_bound - tma_core_bound`, and many thresholds reference sibling `tma_*` metrics.

Dependencies:
- Cross-file visible dependencies include uncore cache/interconnect events such as `UNC_CHA_TOR_INSERTS.*`, `UNC_CHA_REQUESTS.*`, `UNC_CHA_CLOCKTICKS`, `UNC_UPI_TxL_FLITS.ALL_DATA`.
- Many expressions also reference events not defined in this subset, including core events (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.ANY`, `TOPDOWN_*`) and other uncore units (`UNC_M_CAS_COUNT_*`, `UNC_IIO_*`, `UNC_P_*`), so correctness depends on the broader Sierra Forest PMU event set.

Integration role:
- This is the user-facing layer for `perf stat`-style reporting: raw event catalogs feed these formulas, and these formulas normalize counts into percentages, bandwidth, latency, IPC/CPI, NUMA ratios, and topdown diagnoses.

Risks:
- Many expressions divide by counters that may be zero or absent; only a few guard explicitly against zero (`smi_cycles`).
- String-level coupling is strict: any rename or mismatch in upstream raw event names breaks formulas silently or at parse time.
- Threshold logic is embedded in data; changing one foundational metric can alter perf’s diagnostic highlighting.
- Metrics using occupancy/count/time normalization are sensitive to package count and source multiplicity assumptions.

Study notes:
- Read the file as three layers: raw counter normalization, domain metrics (power/cache/TLB/IO/memory), then `tma_*` topdown decomposition.
- The `io_*`, `llc_*`, `memory_*`, and `numa_*` metrics are the clearest bridge from raw uncore events to actionable platform behavior.
- `tma_info_system_cpu_utilization` is reused as the implementation of `cpu_utilization`, showing intentional aliasing rather than duplication.
