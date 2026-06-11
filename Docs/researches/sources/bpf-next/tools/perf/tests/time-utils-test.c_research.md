# Research: sources/bpf-next/tools/perf/tests/time-utils-test.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/time-utils-test.c`
Unit tests for nanosecond-time parsing and range handling. `test__parse_nsec_time` and `test__perf_time__parse_str` validate string→time conversion, while `test__perf_time__parse_for_ranges` checks multi-range parsing, percentage-based slicing against first/last sample times, and `perf_time__ranges_skip_sample` behavior. Dependencies are `time-utils.h`, perf session/evlist interval structures, and a table-driven `test_data` setup. Integration role is parser correctness coverage for time filters used by report/script commands. Study note: percentage ranges are expanded relative to synthetic first/last timestamps in the test data.
