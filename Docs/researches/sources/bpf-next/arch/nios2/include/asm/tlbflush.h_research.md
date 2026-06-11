# Research: sources/bpf-next/arch/nios2/include/asm/tlbflush.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/tlbflush.h`
Purpose: public TLB flush API declarations and page-sized inline wrappers. Important functions are `flush_tlb_all/mm/range/kernel_range`, inline `flush_tlb_page/kernel_page`, and `reload_tlb_page()`. Integration role: used by fault, pgtable, cache, and mapping code.
