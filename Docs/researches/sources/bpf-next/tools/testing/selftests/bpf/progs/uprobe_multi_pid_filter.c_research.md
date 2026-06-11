# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_pid_filter.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi_pid_filter.c`
Purpose: PID-filter correctness for multiple independent `uprobe.multi` consumers. Important symbols: `pids[3]`, `test[3][2]`, `update_pid()`, and `uprobe_multi_{0,1,2}`. Dependencies/integration: each consumer checks whether current PID matches its expected slot. Risks/study: output array stores match/mismatch counts, making bad filter application easy to detect.
