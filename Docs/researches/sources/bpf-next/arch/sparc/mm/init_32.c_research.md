# Research: sources/bpf-next/arch/sparc/mm/init_32.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/init_32.c`
32-bit SPARC memory initialization. It tracks physical banks, computes low/high PFN limits, reserves kernel and initrd memory with memblock, initializes paging through `srmmu_paging_init()`, builds a bitmap of valid physical addresses, exports page-flush helpers, and defines the 32-bit `protection_map`.

Dependencies include firmware-provided `sp_banks`, memblock, SRMMU limits, and PROM helpers. Study notes: highmem handling is bank-based rather than NUMA-like, `arch_mm_preinit()` enforces pkmap/fixmap separation early, and `protection_map` codifies SPARC32 VM flag to page-protection translation.
