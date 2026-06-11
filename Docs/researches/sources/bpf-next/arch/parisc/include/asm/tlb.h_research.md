# Research: sources/bpf-next/arch/parisc/include/asm/tlb.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/tlb.h`
Purpose: arch hooks for generic TLB teardown freeing.

Important symbols/configuration:
- `__pmd_free_tlb()` exists only for 3-level page tables.
- `__pte_free_tlb()` removes page-table descriptors via `tlb_remove_ptdesc()`.

Dependencies/integration:
- Extends `asm-generic/tlb.h`.
- Couples PA-RISC page-table storage to generic MM TLB gather APIs.

Risks/study notes:
- Freeing uses ptdesc conversion helpers; layout assumptions must match page-table allocator internals.
