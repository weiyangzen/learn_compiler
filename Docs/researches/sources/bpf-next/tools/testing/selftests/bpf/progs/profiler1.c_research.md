# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/profiler1.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler1.c`
Purpose: build variant of `profiler.inc.h` with `UNROLL` and `INLINE __always_inline`. Integration role is to compile the shared implementation under aggressive inlining/unrolling to cover verifier/codegen differences.
