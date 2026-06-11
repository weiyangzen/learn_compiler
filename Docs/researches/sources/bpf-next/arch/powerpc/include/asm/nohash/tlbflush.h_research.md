# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/tlbflush.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/tlbflush.h`
- Purpose: TLB flush API for non-hash MMUs, with inline 8xx implementations and externs elsewhere.
- Important symbols/config: `flush_tlb_range`, `local_flush_tlb_mm/page/page_psize`, `flush_tlb_kernel_range`, SMP wrappers, and `MMU_NO_CONTEXT`.
- Dependencies/integration: generic MM code calls these; 8xx uses direct inline `tlbie/tlbia` sequences while other platforms supply C/asm implementations.
- Risks/study notes: 8xx kernel-range flush chooses single-page vs global invalidation by size; SMP vs UP changes the exported macro/function surface.
