# Research: sources/bpf-next/arch/loongarch/mm/init.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/init.c`
- Purpose: MM early init and helpers for zone limits, fixmap population, sparse-vmemmap, memory hotplug, kernel PTE population, and direct-map globals.
- Important symbols: `page_is_ram()`, `arch_zone_limits_init()`, `fixrange_init()`, `populate_kernel_pte()`, `__set_fixmap()`, exported invalid page-table arrays, and optional `execmem_arch_setup()`.
- Dependencies/integration: heavy interaction with `memblock`, page-table allocation helpers, fixmap/highmem, sparsemem, hotplug, and execmem/module mapping.
- Risks: early page-table population has many folded-level conditionals; `__set_fixmap()` assumes empty PTEs and logs `pte_ERROR` rather than overwriting; hotplug and vmemmap stubs depend on broader MM expectations.
- Study notes: `swapper_pg_dir`, `invalid_pg_dir`, and invalid lower-level tables are foundational to the arch page-table model.
