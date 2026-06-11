# Research: sources/bpf-next/arch/arc/include/asm/pgtable-levels.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/pgtable-levels.h`
Defines virtual-address splits and page-table level folding for 2/3/4-level ARC paging. It computes `PGDIR_SHIFT`, optional `PUD_SHIFT`/`PMD_SHIFT`, pointer counts, and level access macros (`pgd/p4d/pud/pmd/pte_*`). Integration role is address-translation geometry used across MM. Risk: formulas vary with page size and hugepage config, so any consumer assuming fixed shifts is wrong.
