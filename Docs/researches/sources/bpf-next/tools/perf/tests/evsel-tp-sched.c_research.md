# Research: sources/bpf-next/tools/perf/tests/evsel-tp-sched.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/evsel-tp-sched.c`
- Purpose: checks tracepoint field metadata for `sched_switch` and `sched_wakeup`, especially field size and signedness.
- Important symbols/config: `evsel__test_field()` validates `tep_format_field` properties; test cases are registered with a skip reason of `"permissions"`.
- Dependencies/integration: depends on tracepoint parsing (`evsel__newtp`) and libtraceevent field descriptors.
- Risks/study notes: field sizes are ABI-sensitive, especially `prev_state` using `sizeof(long)`; this is a compact example of perf validating tracepoint format parsing rather than runtime counting.
