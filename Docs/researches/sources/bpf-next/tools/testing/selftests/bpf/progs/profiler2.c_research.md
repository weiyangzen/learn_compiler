# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/profiler2.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler2.c`
Purpose: second build variant of the profiler with `UNROLL` disabled and `INLINE` empty, plus `barrier_var(var)` as a no-op macro. Study note: it exists to test the same logic under different compiler/verifier shapes rather than different runtime behavior.
