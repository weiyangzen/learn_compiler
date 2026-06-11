# Research: sources/bpf-next/arch/arm64/include/asm/tlb.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/tlb.h`
Purpose: arm64 `mmu_gather` integration and page-table page freeing hooks. It computes a TLBI level hint from `mmu_gather` bookkeeping, implements `tlb_flush()` over `__flush_tlb_range()`/`flush_tlb_mm()`, and routes freed page-table pages to `tlb_remove_ptdesc()`, skipping folded levels when runtime-disabled. Risk: bad cleared-level bookkeeping downgrades or misguides TLBI hinting.
