# Research: sources/bpf-next/arch/parisc/include/asm/pgalloc.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/pgalloc.h`
Page-table allocation/population helpers: `pgd_alloc`, `pmd_alloc_one`, `pud_populate`, and `pmd_populate_kernel`, with different GFP behavior for `init_mm`. Integration is with generic page-table construction; the physical-address encoding must match the `PxD_*` format from `pgtable.h`.
