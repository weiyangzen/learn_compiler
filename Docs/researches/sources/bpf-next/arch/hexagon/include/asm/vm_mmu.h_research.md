# Research: sources/bpf-next/arch/hexagon/include/asm/vm_mmu.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/vm_mmu.h`
Purpose: raw Hexagon VM MMU encoding constants. Key items: PDE size field values, L2 pointer masks by page size, PTE bits (`T/U/C/R/W/X`), cache encodings, physical-page masks for each page size, and `BIG_KERNEL_PAGE_SHIFT/SIZE`. Dependencies/integration: foundational to page-table setup, boot segment tables, and PTE macros. Risks/study: comments distinguish virtual-machine-level PTEs from real hardware; several consumers assume these bit layouts exactly.
