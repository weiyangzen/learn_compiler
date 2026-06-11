# Research: sources/bpf-next/arch/sparc/include/asm/hibernate.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/hibernate.h`
Purpose: SPARC64 hibernation saved-context layout. Important symbols: `struct saved_context` with window/FP/tick/pstate and globals `g4/g5/g6`. Dependencies: suspend/restore code elsewhere. Integration role: defines minimal CPU register state snapshot needed for hibernation. Risks/study notes: layout is ABI between C and restore assembly.
