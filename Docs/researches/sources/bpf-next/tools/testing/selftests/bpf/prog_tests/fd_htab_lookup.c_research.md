# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fd_htab_lookup.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fd_htab_lookup.c`
- Purpose: concurrency stress test for outer hash-table lookup/update of inner-map FDs. It initializes an outer map, spawns writer and reader pthreads, repeatedly replaces inner arrays, and ensures readers either see consistent values or benign `-ENOENT` when an old map is gone.
- Dependencies/integration: uses `fd_htab_lookup.skel.h`, pthreads, and `bpf_map_get_fd_by_id()`. Risks/study notes: race-heavy by design; error encoding via `ERR_TO_RETVAL()` helps pinpoint failure stage.
