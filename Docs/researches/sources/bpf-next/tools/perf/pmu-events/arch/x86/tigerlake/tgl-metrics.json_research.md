# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/tgl-metrics.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/tgl-metrics.json`

- Purpose: Tiger Lake metric catalog for `perf`, mixing simple power/SMI/TSX ratios with a very large Topdown Microarchitecture Analysis (TMA) tree and “info” helper metrics.
- Important schema fields: `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, optional `PublicDescription`, `MetricThreshold`, `ScaleUnit`, `MetricConstraint`, `DefaultMetricgroupName`, and `MetricgroupNoGroup`. The file is expression-driven rather than raw event-driven.
- Important symbols/configuration:
  - Power/package residency metrics use `cstate_*`, `msr@tsc@`, `power@energy-pkg@`, and `CORE_POWER.*`.
  - TMA L1/L2/L3/... hierarchy is encoded by names like `tma_backend_bound`, `tma_memory_bound`, `tma_l1_bound`, `tma_ports_utilized_*`, plus grouping tags such as `TopdownL1`, `tma_L4_group`, `tma_issueBW`.
  - Guarded expressions use `if ... else`, `has_event(...)`, `max`, and `min`; some metrics explicitly tolerate multiplexing or optional events.
  - `MetricConstraint: "NO_GROUP_EVENTS"` marks formulas likely needing isolated scheduling because they combine many counters.
- Dependencies visible here:
  - Cross-references raw core events (`BR_*`, `IDQ.*`, `MEM_*`, `OFFCORE_*`, `EXE_ACTIVITY.*`, `MSR` aliases).
  - Cross-file dependencies include Tiger Lake uncore events such as `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_CLOCK.SOCKET`, and VM/TLB events such as `DTLB_*` and `ITLB_*`.
- Integration role: this is the semantic layer that turns PMU event JSON catalogs into user-facing derived metrics, thresholds, and perf report groupings.
- Risks:
  - Heavy formula chaining means one bad base event definition or unsupported PMU event can invalidate many downstream metrics.
  - Some expressions divide by counters with no explicit zero guard; correctness depends on perf’s expression semantics and event availability.
  - Thresholds are heuristic, not architectural truth; they encode tuning guidance and may be noisy under multiplexing or SMT.
  - Several metrics depend on uncore/package counters while many others are per-thread or per-core, so scope mismatches matter.
- Study notes:
  - Read it as a DAG: `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring` are foundational.
  - “info” metrics are not just summaries; many are support nodes reused inside higher-level bottleneck formulas.
  - The file shows how perf’s metric DSL models architectural concepts without embedding code.
