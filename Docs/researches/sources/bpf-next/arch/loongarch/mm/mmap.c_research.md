# Research: sources/bpf-next/arch/loongarch/mm/mmap.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/mmap.c`
- Purpose: LoongArch address-selection policy for `mmap`, plus kernel/physical address validation helpers.
- Important symbols: `arch_get_unmapped_area_common()`, bottom-up/top-down wrappers, `__virt_addr_valid()`, `valid_phys_addr_range()`, and `valid_mmap_phys_addr_range()`.
- Dependencies/integration: integrates generic VMA search with LoongArch cache-color alignment (`SHMLBA`/`COLOUR_ALIGN`), huge-page file alignment, KFENCE, memblock, and physical-address-width limits.
- Risks: shared mappings enforce aliasing constraints; top-down allocator falls back to bottom-up on failure; physical-range validation is strict about contiguous map-memory coverage.
- Study notes: this file captures user-visible mmap placement behavior on the architecture.
