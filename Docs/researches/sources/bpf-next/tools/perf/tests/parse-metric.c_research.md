# Research: sources/bpf-next/tools/perf/tests/parse-metric.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/parse-metric.c`
- Purpose: validates metric parsing and metric-expression evaluation using synthetic event counts instead of live sampling.
- Key symbols: `load_runtime_stat()` seeds aggregate counts into each `evsel`; `compute_single()` finds a `metric_expr` in `evlist->metric_events` and runs `test_generic_metric`; testcases cover single metrics (`IPC`, `Frontend_Bound_SMT`, `cache_miss_cycles`, `DCache_L2_Hits/Misses`, `L1D_Cache_Fill_BW`), recursion detection (`M1`, `M3`), and a metric group.
- Dependencies/integration: uses `find_core_metrics_table("testarch", "testcpu")`, `metricgroup__parse_groups_test`, stat allocation helpers, and the expression engine beneath metric formulas.
- Risks/study notes: the file is tightly coupled to the contents of the test metric table for `testarch/testcpu`; exact floating-point equality is asserted, so the formulas and helper functions are expected to be deterministic.
