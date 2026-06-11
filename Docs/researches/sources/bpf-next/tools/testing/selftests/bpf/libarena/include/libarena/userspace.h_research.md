# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/userspace.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/userspace.h`
Userspace helper layer for driving libarena selftests through `bpf_prog_test_run_opts()`. Important helpers are `libarena_run_prog[_args]()`, program-name filters (`libarena_is_test_prog`, `libarena_is_asan_test_prog`), arena base discovery, globals-page discovery via `mincore()`, and `libarena_asan_init()` orchestration. Dependencies are libbpf/libbpf helpers plus runtime structs from libarena headers. Risk/study note: `libarena_get_globals_pages()` infers trailing resident pages as “globals,” so it is tightly coupled to arena mapping layout expected by the ASAN runtime.
