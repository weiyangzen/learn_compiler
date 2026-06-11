# Research: sources/bpf-next/arch/mips/include/asm/compiler.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/compiler.h`
Purpose: MIPS compiler/ISA glue macros and workarounds. Key symbols: `barrier_before_unreachable()`, `GCC_OFF_SMALL_ASM()`, `MIPS_ISA_LEVEL`, `MIPS_ISA_ARCH_LEVEL`. Dependencies/integration: referenced by assembly, bitops, cmpxchg, atomics, and low-level inline asm to pick correct ISA strings and prevent GCC reordering bugs. Study note: comments document a specific historical GCC unreachable/delay-slot issue that motivates the `.insn` barrier.
