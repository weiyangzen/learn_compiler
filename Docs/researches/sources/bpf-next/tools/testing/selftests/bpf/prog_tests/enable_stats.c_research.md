# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/enable_stats.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/enable_stats.c`
- Purpose: verifies `bpf_enable_stats(BPF_STATS_RUN_TIME)` causes runtime stats to populate for an attached program. It loads/attaches/detaches once, then reads `bpf_prog_info.run_time_ns` and `run_cnt`.
- Dependencies/integration: uses `test_enable_stats.skel.h` and `bpf_prog_get_info_by_fd()`. Risks/study notes: tiny test, but it assumes one attach/detach cycle is enough to accumulate nonzero runtime.
