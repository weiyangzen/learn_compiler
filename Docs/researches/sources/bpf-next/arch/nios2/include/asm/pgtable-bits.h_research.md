# Research: sources/bpf-next/arch/nios2/include/asm/pgtable-bits.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/pgtable-bits.h`
Purpose: defines hardware and software PTE bit assignments. Hardware bits include `_PAGE_GLOBAL/_EXEC/_WRITE/_READ/_CACHED`; software bits include `_PAGE_PRESENT/_ACCESSED/_DIRTY` and swap-exclusive `_PAGE_SWP_EXCLUSIVE`. Integration role: shared bit contract for TLB, page-table, swap, and cache code; study note: comments say software bits read back as zero in hardware, so software must preserve semantics itself.
