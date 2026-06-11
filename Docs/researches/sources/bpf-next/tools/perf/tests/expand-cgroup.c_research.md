# Research: sources/bpf-next/tools/perf/tests/expand-cgroup.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/expand-cgroup.c`
- Purpose: validates `evlist__expand_cgroup()` by cloning an input event list across cgroups `"A,B,C"` and checking name, cgroup binding, and grouping metadata preservation.
- Key symbols: `test_expand_events()` snapshots original `evsel->name`, remembers `evsel__is_group_event()` and `core.nr_members`, then asserts expanded `evlist->core.nr_entries == nr_events * nr_cgrps`; helper entry points cover default events, explicit grouped events, libpfm events, and metric-derived events.
- Dependencies/integration: exercises `evlist`, `parse_events`, `metricgroup__parse_groups_test`, `parse_libpfm_events_option`, and fake metric tables from `pmu-events`; registered via `DEFINE_SUITE`.
- Risks/study notes: `expand_libpfm_events()` treats empty output as “libpfm not enabled” and quietly falls through to the common validator, so environment capability affects behavior; global `symbol_conf.event_group` is mutated and not restored here, so this test assumes suite-level isolation.
