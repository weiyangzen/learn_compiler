# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/compute_live_registers.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/compute_live_registers.c`
- Purpose: thin wrapper that delegates entirely to generated subtests with `RUN_TESTS(compute_live_registers)`.
- Dependencies/integration: only includes `compute_live_registers.skel.h` and `test_progs.h`. Risks/study notes: no local orchestration logic here; behavior is entirely in the generated BPF-side test suite.
