# Research: sources/bpf-next/arch/arc/include/asm/page.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/page.h`
Core ARC page definitions and typed page-table wrappers. It handles PAE40 physical mask width, page-copy/clear helpers, defines `pgd_t/pud_t/pmd_t/pte_t/pgprot_t`, chooses `pfn_valid` policy depending on HIGHMEM, and maps `__pa/__va` as identity over ARC link/physical addresses. Integration role is fundamental MM ABI. Risks: comments warn that “virt” is really link/program address, and careless `virt_to_pfn` use can truncate in PAE40 builds.
