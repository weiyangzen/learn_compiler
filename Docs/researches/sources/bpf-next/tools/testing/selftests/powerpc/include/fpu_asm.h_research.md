# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/fpu_asm.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/fpu_asm.h`
Purpose: macros and helper routine for saving/loading nonvolatile FPU registers in test assembly. Important pieces are `PUSH_FPU`, `POP_FPU`, and `load_fpu`. Integration is mainly in the math tests; study note is that the helper intentionally “clobbers” FPU state and should not be called from ordinary C code.
