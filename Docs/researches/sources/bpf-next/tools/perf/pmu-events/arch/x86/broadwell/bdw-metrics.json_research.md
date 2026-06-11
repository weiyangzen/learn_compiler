# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/bdw-metrics.json

Source group: `group-004465-d798b3b51185`
Grouped report: `Docs/researches/groups/group-004465-d798b3b51185_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/bdw-metrics.json`
- Purpose: declarative derived-metric catalog for Broadwell `perf`, spanning power/SoC summary metrics and a large Topdown/TMA hierarchy (`TopdownL1` through `TopdownL6`).
- Important schema fields are `MetricName`, `MetricExpr`, `MetricGroup`, `MetricThreshold`, `MetricConstraint`, `ScaleUnit`, and occasional `MetricgroupNoGroup`/`PublicDescription`. The file is expression-heavy rather than event-definition-heavy.
- Important symbols/configuration:
  - Base counter/event references such as `L1D.REPLACEMENT`, `L2_RQSTS.*`, `MEM_LOAD_UOPS_*`, `OFFCORE_REQUESTS_*`, `BACLEARS.ANY`, `IDQ.*`, `FP_ARITH_INST_RETIRED.*`.
  - Pseudo-events and runtime variables such as `msr@tsc@`, `msr@aperf@`, `msr@smi@`, `power@energy-pkg@`, `duration_time`, `#SMT_on`, `#num_dies`, `#num_cpus_online`, `#core_wide`.
  - Derived metrics depend on each other extensively, e.g. `tma_backend_bound`, `tma_memory_bound`, `tma_fetch_latency`, `tma_fp_arith`.
- Dependencies visible in this subset:
  - Frontend metrics consume events from `frontend.json`.
  - Cache/memory metrics consume events from `cache.json`.
  - FP metrics consume `FP_ARITH_INST_RETIRED.*` from `floating-point.json`.
  - Many referenced events/symbols are not defined in the provided subset, so this file is only one layer of a larger metric graph.
- Integration role: this is the user-facing semantic layer. The lower JSONs define raw events; this file turns them into normalized percentages, rates, and heuristics that `perf` can present and threshold.
- Risks:
  - Heavy cross-metric dependency means missing or renamed base events can break many formulas.
  - `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` constraints are operationally important; ignoring them would distort results.
  - Some formulas intentionally approximate or overlap, and several descriptions warn about overcounting or heuristic behavior.
  - Expressions mix raw counts, per-core/per-thread clocks, and socket-level counters; scope mismatches are easy to introduce.
- Study notes: read this as a layered DAG. Start with `tma_frontend_bound`, `tma_bad_speculation`, `tma_retiring`, `tma_backend_bound`, then descend into `fetch_*`, `memory_*`, `ports_*`, and FP subtrees.
