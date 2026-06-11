# Research: sources/bpf-next/tools/perf/arch/x86/util/topdown.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/topdown.c`
- Purpose: x86 helpers for topdown perf metrics detection and synthetic insertion of the `slots` leader event.
- Important symbols/configuration: `TOPDOWN_SLOTS`, `topdown_sys_has_perf_metrics()`, `arch_is_topdown_slots()`, `arch_is_topdown_metrics()`, `arch_topdown_sample_read()`, and `topdown_insert_slots_event()`.
- Dependencies/integration/risks: depends on raw PMU encoding (`PERF_TYPE_RAW`) and event grouping semantics; the inserted event copies many properties from the metric event, so future `evsel` fields must stay in sync if cloning semantics matter.
