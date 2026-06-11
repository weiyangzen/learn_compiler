# Research: sources/bpf-next/tools/perf/tests/shell/ftrace.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/ftrace.sh`
- Purpose: root-only smoke tests for `perf ftrace` list/trace/latency/profile subcommands.
- Important symbols/config: `test_ftrace_list()` collects sleep-related syscall names; `test_ftrace_trace()` verifies one appears in traced output; `test_ftrace_latency()` targets that function; `test_ftrace_profile()` checks for a long `clock_nanosleep` sample line.
- Dependencies/integration: requires root and working ftrace plumbing.
- Risks/study notes: syscall naming is architecture-dependent, so the script discovers candidate names first instead of hardcoding one.
