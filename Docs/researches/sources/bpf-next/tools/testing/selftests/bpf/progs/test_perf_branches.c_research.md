# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_perf_branches.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_perf_branches.c`
Perf-event branch-stack reader test using `bpf_read_branch_records()` into both stack and global buffers. Important outputs are `required_size_out`, `written_stack_out`, `written_global_out`, `run_cnt`, and `valid`. It integrates as helper contract coverage for branch record sizing and record copying.
