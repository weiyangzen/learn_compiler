# Research: sources/bpf-next/arch/microblaze/include/asm/tlbflush.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/tlbflush.h`
Purpose: MicroBlaze TLB flush API wrappers over `_tlbie/_tlbia`. It defines local/global flush helpers, empty `flush_tlb_kernel_range`, no-op `update_mmu_cache_range`, and trivial `flush_tlb_pgtables`. Study note: this architecture largely falls back to whole-TLB invalidation.
