# Research: sources/bpf-next/arch/sparc/include/uapi/asm/swab.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/swab.h`
Purpose: arch-optimized byte-swap loads for SPARC64. Important symbols: `__arch_swab16p`, `__arch_swab32p`, `__arch_swab64p`, using little-endian ASI loads via `ASI_PL`; 32-bit falls back to generic `__SWAB_64_THRU_32__`. Integration/risk/study: these helpers assume SPARC64 ASI semantics and are sensitive to pointer alignment and inline-asm constraints.
