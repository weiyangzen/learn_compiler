# Research: sources/bpf-next/arch/m68k/include/asm/sun3mmu.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/sun3mmu.h`
Purpose: Sun3 custom MMU register map and inline accessors. Key symbols: PMEG/context counts, control-space addresses `AC_*`, bus-error bits, `sun3_get/put_{segmap,pte,context}()`, `sun3_ioremap()`. Integration/risk/study: relies on alternate function-code access via `movs.h`; all Sun3 MMU/TLB code is built on these primitives.
