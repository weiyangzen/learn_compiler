# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json

Source group: `group-004507-8b4c81d46e1c`
Grouped report: `Docs/researches/groups/group-004507-8b4c81d46e1c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json`

Purpose: large derived-metric catalog for Lunar Lake, combining raw PMU events into user-facing ratios and hierarchies: power/C-state, SMI, Topdown levels, frontend/backend/memory breakdowns, bottleneck estimates, instruction-mix, bandwidth/latency, TLB, branch, FP/int vector, and system summaries.

Important symbols/configuration:
- Core syntax is `MetricExpr` using `perf` metric language, with raw references like `cpu_atom@EVENT@`, `cpu_core@EVENT@`, `msr@tsc@`, and synthetic terms like `duration_time`, `#num_cpus_online`, `#num_dies`.
- Grouping metadata is extensive: `MetricGroup`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, and constraints such as `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, `NO_THRESHOLD_AND_NMI`.
- Thresholding is explicit via `MetricThreshold`; many metrics also set `ScaleUnit` to percentages.
- The file defines parallel metric universes for `cpu_atom` and `cpu_core`, often reusing `MetricName` such as `tma_backend_bound`, `tma_frontend_bound`, `tma_retiring`.

Dependencies and integration role:
- Depends on raw events from this Lunar Lake PMU directory, especially frontend and memory tables, plus MSR, power, cstate, and uncore/socket counters.
- Serves as the higher-level analysis layer that `perf stat -M` style tooling can expose; most of the repo value here is in composing raw counters into actionable interpretations.

Risks:
- Many expressions divide by counters that may be zero; only a subset is guarded with `if` or `max(0, ...)`.
- Reused `MetricName`s across `cpu_atom` and `cpu_core` imply unit-scoped resolution is mandatory.
- Deep formula chains depend on sibling metrics (`tma_*` referencing other `tma_*`), so load order and cycle-free evaluation matter.
- Some bottleneck formulas are heuristic and overlapping by design; they should not be treated as exact partitioning without respecting the comments/`PublicDescription`.
- Constraints like `NO_GROUP_EVENTS` indicate real scheduling limitations; forcing grouped collection may break accuracy or availability.

Study notes:
- The atom section is simpler and event-direct: topdown numerators are mostly `TOPDOWN_*` events normalized by `8 * CPU_CLK_UNHALTED.CORE`.
- The core section is much richer and reconstructs Intel TMA trees with multi-level drilldowns and “bottleneck” summaries.
- Frontend metrics clearly bridge from `frontend.json`: `tma_dsb_switches`, `tma_lcp`, `tma_icache_misses`, `tma_unknown_branches`, `tma_ms_switches`, etc.
- Memory/TLB metrics bridge from `memory.json` and related load/store/offcore events: `tma_dtlb_*`, `tma_l1_bound`, `tma_mem_latency`, `tma_store_bound`, and page-walk breakdowns.
