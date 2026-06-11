# Research: sources/bpf-next/arch/mips/include/asm/bug.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/bug.h`
Purpose: architecture-specific `BUG()`/`BUG_ON()` implementation. Key symbols: inline `BUG()`, `__BUG_ON()`, `HAVE_ARCH_BUG`, `HAVE_ARCH_BUG_ON`. Dependencies/integration: uses `break BRK_BUG` or `tne` depending on ISA level, then falls back to generic bug infrastructure. Risks/study: `BUG_ON()` only gets the optimized trap form for ISA levels above MIPS I.
