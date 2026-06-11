# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted_fail__global_subprog.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_refcounted_fail__global_subprog.c`
Negative verifier case where a global subprogram (`subprog_release`) reuses raw context to release a referenced argument after the caller already released it. The expected log highlights invalid context access because the reference may already be gone, so this file studies aliasing/lifetime across global subprogram boundaries.
