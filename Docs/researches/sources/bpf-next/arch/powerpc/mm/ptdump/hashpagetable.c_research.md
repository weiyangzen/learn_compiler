# Research: sources/bpf-next/arch/powerpc/mm/ptdump/hashpagetable.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/hashpagetable.c`
Implements a separate debugfs dump of the hash page table itself, not just Linux page tables. It traverses kernel linear mappings, kernel page tables, and vmemmap; looks up corresponding HPTEs via native or pseries hypervisor reads (`native_find()`, `pseries_find()`); decodes base/actual page size and RPN from HPTE V/R words; and prints annotated ranges to `kernel_hash_pagetable`.

Dependencies are hash MMU globals (`mmu_psize_defs`, VSID/hash helpers, `htab_address`, `htab_hash_mask`), firmware/hypervisor wrappers, and vmemmap backing lists. Integration role is debug-only and skipped entirely when radix is enabled. Risks: this logic assumes hash MMU encoding details precisely; mismatched page-size decoding can make a valid HPTE appear absent or mis-sized.
