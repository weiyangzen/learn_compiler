# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/st_asan_common.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/st_asan_common.h`
Small shared test helper header for ASAN selftests. It provides `print_asan_map_state()`, `asan_validate_addr()`, `asan_validate()`, `ST_PAGES`, and a sample `struct blob`. Integration role is reducing repeated verifier-heavy validation logic across BPF ASAN tests. Study note: `asan_validate_addr()` resets the global violation flag as part of checking expectations, so test order matters.
