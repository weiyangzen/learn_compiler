# Research: sources/bpf-next/tools/perf/tests/pmu-events.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/pmu-events.c`
- Purpose: large correctness suite for generated PMU event tables, alias generation, and metric parsing.
- Important symbols/config: `perf_pmu_test_event` / `perf_pmu_test_pmu` define expected core, uncore, and system PMU aliases; `compare_pmu_events()` and `compare_alias_to_test_event()` do strict field-by-field validation; `test__pmu_event_table()` walks generated tables from `find_core_events_table()` / `find_sys_events_table()`.
- Dependencies/integration: deeply tied to PMU JSON generation (`../pmu-events/pmu-events.h`), PMU alias loading (`pmu_add_cpu_aliases_table()`, `pmu_add_sys_aliases()`), parse-events, metricgroup parsing, and expression evaluation.
- Risks/study notes: very coupled to generated tables and naming conventions. The later metric tests (`test__parsing`, `test__parsing_fake`, `test__parsing_threshold`) also validate that metric expressions and thresholds parse under fake PMUs, with explicit exceptions for known broken metrics (`M1`, `M2`, `M3`).
