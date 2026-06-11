# Research: sources/bpf-next/arch/arc/mm/init.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/init.c`
Purpose: early memory discovery and zone/highmem initialization for ARC. Important symbols are `swapper_pg_dir`, `arc_get_mem_sz`, `setup_mem_sz` (`mem=` override), `early_init_dt_add_memory_arch`, `arch_zone_limits_init`, `setup_arch_memory`, `arch_mm_preinit`, and ARC-specific `pfn_valid` under `CONFIG_HIGHMEM`. Dependencies are memblock, DT memory parsing, initrd reservation, highmem bookkeeping, and architecture link/base constants. Integration role: it converts DT/cmdline memory descriptions into `memblock`, PFN limits, zone limits, and highmem metadata used by the rest of MM. Risk/study note: highmem on ARC can be numerically below lowmem or separated by large holes, so `arch_pfn_offset` and custom `pfn_valid()` are essential to avoid assuming a contiguous mem_map layout.
