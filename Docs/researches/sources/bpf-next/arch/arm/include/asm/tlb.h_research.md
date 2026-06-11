# Research: sources/bpf-next/arch/arm/include/asm/tlb.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/tlb.h`
Purpose: ARM integration of generic TLB gather with ARM page-table peculiarities. Key symbols/config: `__pte_free_tlb()` adjusts range for classic 2-level tables mapping two 1MB PMDs per PTE page; `__pmd_free_tlb()` only matters on LPAE; nommu path stubs out flushing. Dependencies/integration: used during unmap/free page-table teardown. Risks/study notes: classic ARM’s split/hardware PTE-table layout leaks into gather range accounting here.
