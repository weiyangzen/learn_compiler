# Research: sources/bpf-next/arch/arc/include/asm/pgtable.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/pgtable.h`
Thin top-level ARC pgtable include tying together `pgtable-levels.h`, PTE bit definitions, `page.h`, and `mmu.h`, plus `USER_PTRS_PER_PGD` and `swapper_pg_dir` declaration. Integration role is the main include point for ARC page-table code.
