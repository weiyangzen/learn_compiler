# Research: sources/bpf-next/tools/testing/selftests/powerpc/security/branch_loops.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/security/branch_loops.S`
Purpose: assembly microbenchmarks used by the Spectre v2 test to exercise branch prediction structures. `pattern_cache_loop` walks an eight-state jump table to drive P9 pattern cache behavior; `indirect_branch_loop` repeatedly executes an indirect branch through CTR for older CPUs. Dependencies: `ppc-asm.h` macros and ELF GOT access patterns. Integration role: provides deterministic branch streams whose misprediction rates are sampled by `spectre_v2.c`. Risks/study notes: behavior is microarchitecture-specific by design; the `ITER_SHIFT 31` loop count is very large, so the PMU test depends on these loops dominating execution.
