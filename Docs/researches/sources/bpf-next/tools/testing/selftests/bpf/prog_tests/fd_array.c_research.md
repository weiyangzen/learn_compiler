# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fd_array.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fd_array.c`
- Purpose: user-space-only tests for `bpf_prog_load_opts.fd_array`. It builds trivial XDP programs referencing one map, then checks how extra map/BTF FDs are retained, deduplicated, rejected, or bounded; helper routines inspect program map IDs and object existence after FD closure.
- Dependencies/integration: uses raw map/BTF creation APIs, `bpf_prog_get_info_by_fd()`, `bpf_map_get_fd_by_id()`, and `bpf_btf_get_fd_by_id()`. Risks/study notes: good reference for program-side ownership semantics of external FDs; some cleanup paths intentionally ignore invalid-close errors.
