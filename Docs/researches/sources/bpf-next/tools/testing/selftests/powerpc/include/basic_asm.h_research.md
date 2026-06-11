# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/basic_asm.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/basic_asm.h`
Purpose: shared assembly convenience macros for stack frames, register-width abstraction, and immediate loading across 32/64-bit ABIs. Important content includes `PPC_LL/PPC_STL`, stack-frame layout macros for ELFv1/ELFv2, `PUSH_BASIC_STACK`/`POP_BASIC_STACK`, and `OP_REGS`. Integration is foundational for handwritten assembly tests; risk is that ABI assumptions are encoded in macros and must match the toolchain’s calling convention.
