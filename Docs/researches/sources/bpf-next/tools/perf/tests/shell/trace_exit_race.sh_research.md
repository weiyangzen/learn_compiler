# Research: sources/bpf-next/tools/perf/tests/shell/trace_exit_race.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/trace_exit_race.sh`
Regression test for losing the final traced syscall during process exit. It runs `perf trace --no-comm -e syscalls:sys_enter_exit_group true` ten times, appending output to a temp file, and asserts exactly ten lines match the expected regex. Dependencies are root and `perf trace` stability. Integration role is a race detector around shutdown/flush behavior. Study note: `-v` mode prints non-matching lines for diagnosis.
