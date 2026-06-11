# Research: sources/bpf-next/tools/perf/util/time-utils.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/time-utils.c`
Parses and formats perf time intervals, including absolute `sec.nsec` ranges, comma-separated multiple ranges, and percent-based slices over a session’s sample-time span. Important functions are `parse_nsec_time`, `perf_time__parse_str`, `perf_time__percent_parse_str`, `perf_time__parse_for_ranges_reltime`, skip predicates, and timestamp formatters. Dependencies include `perf_session`, `evlist` first/last sample times, libc parsing, and kernel time constants; this code underpins `--time` style filtering. Risks are string-format ambiguity and silent assumptions about sorted non-overlapping intervals.
