# Research: sources/bpf-next/tools/perf/tests/parse-events.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/parse-events.c`
- Purpose: the main parser regression suite for perf event strings, PMU syntax, modifiers, grouping, aliases, tracepoints, breakpoints, and term parsing.
- Key symbols/config: helpers `TEST_ASSERT_EVLIST`/`TEST_ASSERT_EVSEL` dump rich diagnostics; `num_core_entries()` models wildcard expansion across core PMUs; dozens of `test__checkevent_*` functions assert exact `perf_event_attr` fields, group structure, leader/sample-read behavior, naming, and config packing; the data tables `test__events`, `test__events_pmu`, and `test__terms` define the corpus.
- Dependencies/integration: exercises `__parse_events`, PMU enumeration, sysfs PMU event directories, tracepoint discovery, alias lookup, fake PMU parsing, and term parsing; this file is effectively the contract test for perf’s CLI event grammar.
- Risks/study notes: many expectations are host- and build-dependent (`intel_pt`, core PMU count, tracepoint availability, alias files, s390 KVM tracepoints, ACR support); failures here usually indicate parser/semantic regressions, not just formatting drift.
