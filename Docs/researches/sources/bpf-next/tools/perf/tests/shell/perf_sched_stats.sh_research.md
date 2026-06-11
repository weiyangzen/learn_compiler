# Research: sources/bpf-next/tools/perf/tests/shell/perf_sched_stats.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/perf_sched_stats.sh`
CLI test coverage for the `perf sched stats` subcommand family: `record`, `report`, live mode, and `diff`. It requires root up front, uses two temp perf.data files, and validates success via expected strings like `Description` or successful command exit. Dependencies are `perf sched stats` support and root permissions. Integration role is smoke/behavior validation for the sched-stats UX rather than deep numeric correctness. Risk is output-text coupling.
