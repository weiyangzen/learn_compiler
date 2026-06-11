# Research: sources/bpf-next/arch/powerpc/kernel/head_85xx.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_85xx.S`
Purpose: e500/85xx Book E entry and exception code, with relocatable support, TLB bootstrap, Book E interrupt vectors, TLB miss handlers, SPE support, SMP secondary startup, and KASLR-style helper TLB creation/restoration. Important symbols are `_start`, `__early_start`, `interrupt_base`, `finish_tlb_load`, `get_phys_addr`, `create_kaslr_tlb_entry`, `switch_to_as1`, and `restore_to_as0`; major config knobs are `CONFIG_RELOCATABLE`, `CONFIG_DYNAMIC_MEMSTART`, `CONFIG_HUGETLB_PAGE`, `CONFIG_SPE`, `CONFIG_SMP`, and e500/e500mc variants. Dependencies/integration: `head_booke.h`, `85xx_entry_mapping.S`, MAS registers/TLB1, machine/MMU C init, and per-thread save areas; risks are the multi-stage relocation flow, address-space switching helpers, hugepage-specific TLB refill path, and subtle fault/bailout behavior in the hand-written miss handlers.
