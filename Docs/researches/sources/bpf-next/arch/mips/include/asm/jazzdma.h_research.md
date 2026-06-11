# Research: sources/bpf-next/arch/mips/include/asm/jazzdma.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/jazzdma.h`
Public interface for the Jazz R4030 virtual DMA layer. Important symbols are the `vdma_*` allocator/translation/control APIs, page-table geometry (`VDMA_PAGESIZE`, `VDMA_PGTBL_ENTRIES`), `VDMA_PGTBL_ENTRY`, and R4030 per-channel register/bit definitions. It depends on a matching `jazzdma.c` implementation and on `jazz.h`-style R4030 MMIO conventions; its role is to give drivers a stable abstraction over the translation-table-backed DMA engine. Risks/study notes: the API mixes physical and logical address spaces, page macros only claim correctness for physical addresses, and mode/enable bits are tightly hardware-specific.
