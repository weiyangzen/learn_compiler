# Research: sources/bpf-next/arch/mips/ralink/of.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/ralink/of.c`
- Purpose: early Ralink/MTMIPS platform setup from devicetree. It remaps system-controller and memory-controller MMIO, loads the built-in FDT, registers buses, and finalizes RAM discovery.
- Key symbols: exported `rt_sysc_membase`, private `rt_memc_membase`, `mtmips_memc_match[]`, `mtmips_sysc_match[]`, `mtmips_of_remap_node()`, `ralink_of_remap()`, `plat_mem_setup()`, `plat_of_setup()`.
- Dependencies/integration: relies on OF/FDT helpers (`get_fdt`, `__dt_setup_arch`, `early_init_dt_scan_memory`, `__dt_register_buses`), `soc_info` from `common.h`, and memblock APIs. `arch_initcall(plat_of_setup)` binds platform bus discovery to `soc_info.compatible` and `"palmbus"`.
- Risks/study notes: most failures are hard `panic()`s, so DT compatibility/resource mismatches are fatal. Memory sizing falls back through `soc_info.mem_detect`, fixed `mem_size`, or probing bounds; that makes `soc_info` population in SoC-specific code central to boot correctness.
