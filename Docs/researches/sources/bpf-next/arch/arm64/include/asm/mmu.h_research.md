# Research: sources/bpf-next/arch/arm64/include/asm/mmu.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mmu.h`
- Purpose: arm64 MMU context type and a small set of boot/MM declarations related to ASIDs, KPTI, and page-table setup.
- Key symbols/config: `mm_context_t`, `USER_ASID_BIT/FLAG`, `ASID(mm)`, boot functions like `paging_init()` and `create_pgd_mapping()`, `kaslr_requires_kpti()`, and `page_alloc_available`.
- Integration/risk/study: depends on cpufeature and low-level MM init code; the ASID rollover comment is important because it explains the concurrency contract relied on by TLB invalidation paths.
