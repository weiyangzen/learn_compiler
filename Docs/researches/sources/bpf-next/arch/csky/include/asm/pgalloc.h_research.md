# Research: sources/bpf-next/arch/csky/include/asm/pgalloc.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/pgalloc.h`
- Purpose: page-table allocation/population helpers.
- Key symbols: `pmd_populate_kernel`, `pmd_populate`, `pte_alloc_one_kernel`, `pgd_alloc`, declarations `pgd_init`, `pagetable_init`, `mmu_init`, `pre_trap_init`.
- Dependencies/integration: uses physical address translation, highmem, generic pgalloc helpers, optional `CONFIG_CPU_NEED_TLBSYNC` writeback.
- Risks: `pgd_alloc()` copies kernel PGD half and relies on barriers/cache writeback for visibility.
- Study notes: this file is the constructor side of the page-table ABI defined in `page.h`/`pgtable-bits.h`.
