# Research: sources/bpf-next/tools/perf/tests/switch-tracking.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/switch-tracking.c`
Complex internal test for combining `sched_switch` system-wide tracking with other selectively enabled/disabled events and tracking `COMM` records. Important structures are `switch_tracking`, `event_node`, and helpers like `process_sample_event`, `process_events`, and `spin_sleep`; the test toggles a cycles event around `prctl(PR_SET_NAME, ...)` renames and later validates both switch continuity and comm/cycle timing relationships. Dependencies are evlist/evsel, sample parsing, thread/cpu maps, and record configuration internals. Integration role is deep correctness coverage for `evsel->core.system_wide`, tracking events, ordering by sample time, and enable/disable semantics. Risks/study notes: this is one of the denser internal behavior tests; it manually sorts mixed mmap streams by sample timestamp before validation.
