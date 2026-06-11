# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_d_path.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_d_path.c`
`bpf_d_path()` selftest with three fentry programs: inode getattr, file close, and fallocate. It tracks a target PID, stores multiple resolved paths and return codes in globals, and uses counters to index bounded arrays. Integration-wise it validates path extraction in different call contexts; study the strict `MAX_FILES` bounds and the `path_match_fallocate` flag, which only checks non-empty success rather than exact contents.
