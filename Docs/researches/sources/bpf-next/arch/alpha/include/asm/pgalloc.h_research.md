# Research: sources/bpf-next/arch/alpha/include/asm/pgalloc.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/pgalloc.h`
Purpose: page-table allocation/population helpers. Key symbols: `pmd_populate()`, `pmd_populate_kernel()`, `pud_populate()`, `pgd_alloc()`. Depends on `page_to_pa()`, `PAGE_OFFSET`, and generic pgalloc. Role: wires Alpha page table encoding into generic MM allocation flows. Risks/study: `pmd_populate()` stores kernel virtual PTE page addresses in Alpha-specific encoded form.
