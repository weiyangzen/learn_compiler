# Research: sources/bpf-next/arch/s390/mm/init.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/init.c`
- Purpose: early MM initialization for s390: zero pages, zone limits, paging setup, rodata protection, PV/shared-memory setup, per-cpu areas, memory hotplug hooks, and execmem range setup.
- Important symbols: `arch_setup_zero_pages()`, `paging_init()`, `mark_rodata_ro()`, `set_memory_encrypted()/decrypted()`, `pv_init()`, `arch_mm_preinit()`, `setup_per_cpu_areas()`, `arch_add_memory()/arch_remove_memory()`, `execmem_arch_setup()`.
- Dependencies/config: uses memblock, swiotlb, UV protected virtualization helpers, memory hotplug/CMA notifiers, and `CONFIG_EXECMEM`.
- Integration role: central boot path for initializing address-space policy and memory-management capabilities before normal operation.
- Risks: encrypted/decrypted helpers simply toggle UV shared state page-by-page; callers must ensure correct usage context. `execmem_arch_setup()` randomizes within modules range and assumes KASLR/module area invariants.
- Study notes: zero-page allocation scales down for small-memory systems. `pv_init()` forces shared bounce buffers via `swiotlb_init(true, SWIOTLB_FORCE | SWIOTLB_VERBOSE)` when running as a protected virtualization guest.
