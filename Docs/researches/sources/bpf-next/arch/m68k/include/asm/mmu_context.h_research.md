# Research: sources/bpf-next/arch/m68k/include/asm/mmu_context.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mmu_context.h`
Purpose: architecture-specific MMU context switching across ColdFire, Sun3, and classic Motorola MMUs. Key symbols: ColdFire ASID allocator (`NO_CONTEXT`, `context_map`, `get_mmu_context()`, `load_ksp_mmu()`), Sun3 context hooks, 020/030 vs 040/060 switch paths. Integration/risk/study: this is central scheduler/MM glue; ColdFire manually walks page tables and inserts a TLB entry for the kernel stack, so page-table semantics and TLB programming must stay aligned with `mcf_pgtable.h/mcfmmu.h`.
