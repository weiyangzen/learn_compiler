# Research: sources/bpf-next/tools/perf/tests/pmu.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/pmu.c`
- Purpose: tests sysfs PMU format parsing, sysfs event parsing, naming rules, name comparison, wildcard matching, and user-config precedence.
- Important symbols/config: `test_pmu_get()` synthesizes a fake sysfs PMU tree with `type`, `format/*`, and `events/test-event`; `test__pmu_format()` and `test__pmu_events()` assert packed `config/config1/config2`; `test__pmu_usr_chgs()` verifies `evsel__set_config_if_unset()` does not overwrite explicit raw/user-set fields.
- Dependencies/integration: uses PMU discovery/parsing infrastructure (`perf_pmus__add_test_pmu()`, `perf_pmu__config_terms()`, `parse_events()`), plus real sysfs scanning in `test__pmu_event_names()`.
- Risks/study notes: mixes synthetic and real-system validation. The event-name policy in `permitted_event_name()` intentionally tolerates legacy cache-event collisions; the fake-PMU tempdir path is central for understanding how perf consumes sysfs format files.
