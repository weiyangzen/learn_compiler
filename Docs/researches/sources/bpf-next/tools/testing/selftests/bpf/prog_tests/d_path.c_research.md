# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/d_path.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/d_path.c`
- Purpose: validates `bpf_d_path` helper behavior on `fstat` and close paths across pipes, sockets, procfs, device files, deleted files, and directories. `trigger_fstat_events()` captures expected `/proc/<pid>/fd/<n>` symlink targets, triggers BPF hooks, then `test_d_path_basic()` compares returned paths and lengths.
- Dependencies/integration: uses three skeletons for positive and negative cases, custom `syscall_close()` via `close_range`, and per-file arrays in BSS. Risks/study notes: path comparisons depend on kernel `d_path` formatting, including deleted-file suffixes; helper-verifier negative cases only assert load failure.
