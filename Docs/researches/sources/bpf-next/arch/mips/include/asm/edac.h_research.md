# Research: sources/bpf-next/arch/mips/include/asm/edac.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/edac.h`
- Purpose: provides an atomic ECC scrub primitive for non-coherent/error-recovery paths.
- Important symbols/config: `edac_atomic_scrub()` loops over `unsigned long` words and uses LL/SC to perform read-modify-write without changing content.
- Dependencies/integration/risk: depends on MIPS2 LL/SC and `GCC_OFF_SMALL_ASM()` constraints from `asm/compiler.h`. Integration is EDAC memory scrubbing. Risk: only scrubs whole machine words; size must be aligned conceptually, and correctness assumes LL/SC availability/emulation.
