# Research: sources/bpf-next/arch/sparc/kernel/prom_64.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/prom_64.c`
- Purpose: SPARC64 PROM/device-tree support with richer path naming and CPU-node interrogation/population.
- Important symbols: `prom_early_alloc()`, `build_path_component()`, `arch_find_n_match_cpu_physical_id()`, `of_find_node_by_cpuid()`, `of_populate_present_mask()`, `of_fill_in_cpu_data()`, `of_console_init()`.
- Key behavior: path naming varies by bus and platform (`sun4u`, `sun4v`, `upa`, `virtual-devices`, `usb`, `i2c`, `firewire`); CPU iteration populates `cpu_data()` cache/tick/core/proc fields from OF properties.
- Dependencies/integration: depends on `tlb_type`, `cpu_data`, OF property conventions (`reg`, `portid`, `upa-portid`, `cpuid`), and SMP CPU mask helpers.
- Risks/study notes: hypervisor systems bypass some CPU population flows; missing CPU identity properties are fatal in some paths and warnings in others; the `i2c` path helper explicitly notes its address encoding is incomplete.
