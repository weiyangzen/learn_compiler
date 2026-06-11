# Research: sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_abi.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_abi.c`
Purpose: structured kselftest plan for vDSO timing ABI coverage across multiple clock ids and both 32/64-bit time entry points. Important symbols: per-call wrappers like `vdso_test_clock_gettime()`, `vdso_test_clock_getres_time64()`, `vdso_test_time()`, `vdso_clock_name[]`, and fixed `VDSO_TEST_PLAN 38`. Integration role: validates that exported symbols exist and return values match corresponding syscalls closely enough to pass. Risks/study notes: it treats absent symbols as skips, so it is compatibility-oriented rather than strictly requiring every entry point on every arch.
