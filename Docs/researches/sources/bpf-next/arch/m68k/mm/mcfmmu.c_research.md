# Research: sources/bpf-next/arch/m68k/mm/mcfmmu.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/mm/mcfmmu.c`
Purpose: ColdFire-specific MMU boot/setup, TLB-miss fill, and context management. Key symbols are `paging_init()`, `cf_tlb_miss()`, `cf_bootmem_alloc()`, `cf_mmu_context_init()`, `steal_context()`, and the `protection_map[16]`; dependencies include ColdFire MMU register helpers (`mmu_read/write`), page-table walkers, memblock, and generic mm context hooks. Risk centers on manual hardware refill logic, ASID/context exhaustion, and PTE dirty/writeback adjustments on misses; study the `KMAPAREA()` shortcut and how MMUTR/MMUDR fields are derived from software PTE bits.
