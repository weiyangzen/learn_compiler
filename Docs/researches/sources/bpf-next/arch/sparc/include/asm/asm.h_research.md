# Research: sources/bpf-next/arch/sparc/include/asm/asm.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/asm.h`
Purpose: shared assembly macros abstracting 32-bit vs 64-bit branch syntax. Important symbols: `BRANCH32`, `BRANCH_REG_ZERO`, annulled variants. Dependencies: `CONFIG_SPARC64`. Integration role: lets shared assembly source express control flow without duplicating ISA differences. Risks/study notes: 32-bit zero/nonzero macros expand to `cmp` plus branch, not single instruction, so delay-slot/layout assumptions matter.
