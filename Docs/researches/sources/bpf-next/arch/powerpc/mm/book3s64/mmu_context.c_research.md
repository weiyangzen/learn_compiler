# Research: sources/bpf-next/arch/powerpc/mm/book3s64/mmu_context.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/mmu_context.c`
Owns 64-bit MMU context allocation for both hash and radix modes. Hash mode allocates `hash_context`, optional subpage-protection state, and multiple `extended_id[]` context IDs via `hash__alloc_context_id()`/`realloc_context_ids()`; radix mode allocates a PID, programs `process_tb`, and orders the update with `ptesync;isync`. Common paths initialize pte/pmd fragment caches, IOMMU context state, active CPU/copros counters, and destroy paths free IDs, hash context, subpage state, and process-table entries. The core integration risk is dual-mode complexity: init and teardown must match the active MMU mode exactly or stale IDs / table entries survive.
