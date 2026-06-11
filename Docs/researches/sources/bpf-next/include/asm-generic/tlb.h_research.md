# Research: sources/bpf-next/include/asm-generic/tlb.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/tlb.h`
- Purpose: comprehensive generic MMU-gather/TLB-shootdown framework, including range tracking, delayed page-table/page freeing, and config-dependent batching behavior.
- Key symbols/config: `struct mmu_gather`, `tlb_*` lifecycle helpers, table/page removal helpers, range tracking (`start/end`, `cleared_*`, `freed_tables`), flush selection under `CONFIG_MMU_GATHER_*`, optional RCU table freeing, rmap delay, hugepage/unshared-table helpers.
- Dependencies/integration: deeply tied to `mm`, `swap`, `hugetlb`, `cacheflush`, `tlbflush`, page-table alloc/free APIs, and arch flush hooks.
- Risks/study notes: this is the most concurrency- and ordering-sensitive header in the group; the comments are essential because they define the free-vs-invalidate contract and many arch opt-in semantics.
