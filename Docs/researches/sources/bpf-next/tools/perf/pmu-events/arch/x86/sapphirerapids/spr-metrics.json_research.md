# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/spr-metrics.json

Source group: `group-004518-d188306d834b`
Grouped report: `Docs/researches/groups/group-004518-d188306d834b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/spr-metrics.json`

Defines a large architecture-specific metric catalog for Sapphire Rapids x86 PMU analysis. The file is pure JSON: an array of metric objects that translate raw core, uncore, MSR, power, TLB, cache, I/O, NUMA, TSX, and Topdown/TMA counters into named derived metrics.

- Purpose: provide human-facing derived metrics such as `cpi`, `cpu_operating_frequency`, `memory_bandwidth_total`, `upi_data_transmit_bw`, and a very large `tma_*` hierarchy for pipeline bottleneck analysis.
- Important schema fields:
  - `MetricName`: stable exported metric identifier.
  - `MetricExpr`: expression language over PMU events and helper functions.
  - `BriefDescription` and sometimes `PublicDescription`: operator-facing meaning.
  - `MetricGroup`, `DefaultMetricgroupName`, `MetricgroupNoGroup`: logical grouping and default presentation.
  - `ScaleUnit`: unit normalization like `100%`, `1MB/s`, `1GHz`, `1per_instr`.
  - `MetricThreshold`: heuristic trigger for “interesting” values.
  - `MetricConstraint`: special collection limits such as `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_NMI`.
- Dependencies visible in expressions:
  - Raw architectural/core events like `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`.
  - Uncore/server events like `UNC_CHA_*`, `UNC_M_*`, `UNC_UPI_*`, `UNC_IIO_*`.
  - MSR/power/cstate sources like `msr@tsc@`, `msr@aperf@`, `power@energy-pkg@`, `cstate_core@...@`.
  - Pseudo-variables/helpers such as `duration_time`, `#num_packages`, `#num_dies`, `#num_cpus_online`, `#SMT_on`, `#has_pmem`, `#SYSTEM_TSC_FREQ`, `source_count(...)`, `has_event(...)`, `max`, `min`, and inline `if ... else`.
- Integration role: this is the metric-definition layer, not collection logic. It maps low-level event names into reusable perf-visible metrics and organizes them into domains like `Power`, `SoC`, `Summary`, `OS`, `transaction`, and especially multi-level `TopdownL1`..`TopdownL6`.
- Notable structure:
  - A broad “simple metrics” layer for residency, CPI, utilization, bandwidth, and TLB/cache MPIs.
  - A deep derived `tma_*` graph where high-level nodes (`tma_frontend_bound`, `tma_backend_bound`, `tma_retiring`, `tma_bad_speculation`, `tma_memory_bound`) feed many lower-level bottleneck and “info” metrics.
  - Server-specific branches for NUMA, PMEM/CXL-like memory, UPI, CHA occupancy, and socket/uncore clocks.
- Risks and maintenance concerns:
  - Many formulas divide by counters that may be zero; some expressions guard with `if`, `min/max`, or `has_event`, but many do not.
  - The TMA graph is tightly coupled: renaming or removing one base metric can silently break many downstream metrics.
  - Thresholds are heuristic and architecture-tuned; they should not be treated as correctness checks.
  - Collection constraints matter: metrics marked `NO_GROUP_EVENTS`/`NO_GROUP_EVENTS_NMI` may be invalid or expensive under grouped measurement.
  - PMEM/CXL-related formulas are conditionally gated by `#has_pmem`; correctness depends on that environment flag being set consistently.
  - Escaped event syntax in strings (`\\-`, `\\,`, `\\=`) is easy to damage during edits.
- Study notes:
  - Read this file in layers: base counters -> top-level TMA ratios -> sub-bottlenecks -> `tma_info_*` explanatory metrics.
  - Start with the root TMA quartet (`tma_frontend_bound`, `tma_backend_bound`, `tma_retiring`, `tma_bad_speculation`) and then trace dependencies downward.
  - Separate core-local metrics from uncore/socket metrics; units and aggregation assumptions differ significantly.
  - Repeated patterns like `... / INST_RETIRED.ANY`, bandwidth `* 64 / 1e6 / duration_time`, and latency `occupancy / inserts / clocks` reveal the intended normalization conventions.
