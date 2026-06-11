# Research: sources/bpf-next/arch/mips/cobalt/setup.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/setup.c`
- Purpose: Cobalt machine setup covering system-type reporting, reserved I/O regions, IO port base mapping, firmware command line parsing, memory sizing, and early 8250 printk.
- Important symbols: `get_system_type`, `plat_mem_setup`, `prom_init`, `cobalt_reserved_resources`.
- Dependencies/config: board ID from `cobalt.h`, GT64120 IO base, memblock, reboot hooks from `reset.c`.
- Integration role: core platform entry point for Cobalt, analogous to Octeon’s `setup.c` but much smaller.
- Risks: firmware ABI is minimal and hard-coded (`fw_arg0` bit packing, `fw_arg1` argv pointer); memory size comes directly from firmware with no validation here.
- Study notes: reserves classic ISA DMA/keyboard port ranges because the SuperI/O chip occupies them even though Linux does not use those functions.
