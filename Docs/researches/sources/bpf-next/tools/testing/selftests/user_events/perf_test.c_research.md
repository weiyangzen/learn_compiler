# Research: sources/bpf-next/tools/testing/selftests/user_events/perf_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/user_events/perf_test.c`
Purpose: ensures user events appear as usable perf tracepoints and their payload layout matches tracepoint metadata. Important symbols: `perf_event_open`, `get_id()` from the event `id` file, `get_offset()` parsing the `format` file, and tests that mmap the perf ring page, write user events, and inspect raw sample data. Integration role: bridges the user-events producer ABI to perf consumer semantics. Risks/study notes: raw sample inspection assumes expected perf record layout and the parsed field offset; that makes failures highly ABI-sensitive.
