# Research: sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_correctness.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_correctness.c`
Purpose: older-style non-harness correctness test comparing vDSO results to syscalls and, on x86_64, vsyscall `getcpu`. Important symbols: `fill_function_pointers()`, `test_clock_gettime*`, `test_gettimeofday`, `test_time`, `test_getcpu`, and `nerrs` accumulation. Integration role: broad sanity test that timing values are monotonic relative to surrounding syscalls and that `getcpu` honors affinity. Risks/study notes: output is diagnostic rather than TAP-style; sequencing-based assertions can be timing-sensitive under unusual scheduling or clock behavior.
