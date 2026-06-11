# Research: sources/bpf-next/arch/xtensa/mm/mmu.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/mm/mmu.c`
- Purpose: MMU initialization, fixed-range page table setup for highmem/fixmap, and static KIO mapping refresh.
- Key symbols/config: per-CPU `asid_cache` is defined here. `init_pmd()` allocates and clears PTE tables for fixed regions; `paging_init()` wires fixmap/pkmap and calls `kmap_init()`. `init_mmu()` resets TLBCFG, KIO mappings, flushes TLBs, seeds RASID, and initializes `PTEVADDR`.
- Dependencies/integration: central bridge between boot memory allocation and runtime TLB/page-table code. `init_kio()` uses DT-selected `xtensa_kio_paddr` when supported.
- Risks/study notes: ASID and special-register initialization is core architectural state. `init_kio()` only rewrites mappings for specific MMU-v3-style configurations, so that feature matrix matters.
