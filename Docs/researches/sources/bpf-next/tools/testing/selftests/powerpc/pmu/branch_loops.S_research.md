# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/branch_loops.S

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/branch_loops.S`
Defines `indirect_branch_loop`, a tight GOT-based `mtctr`/`bctr` loop with `ITER_SHIFT` determining iteration count. It is a low-level workload generator for branch/PMU studies; dependency is PPC ELF/GOT code generation.
