# Research: sources/bpf-next/arch/mips/cavium-octeon/setup.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/setup.c`
- Purpose: primary Octeon machine setup: boot info ingestion, sysinfo population, clock setup, memory discovery, restart/halt hooks, DT selection, CVMSEG/user I/O setup, kexec support, and early console wiring.
- Important symbols: `prom_init`, `plat_mem_setup`, `device_tree_init`, `octeon_user_io_init`, `octeon_restart`, `octeon_halt`, `octeon_get_clock_rate`, `octeon_get_io_clock_rate`, `prom_putchar`, global `octeon_bootinfo`, `octeon_bootbus_sem`.
- Dependencies/config: almost every Octeon subsystem appears here; boot descriptor from `fw_arg3`, `cvmx_bootmem`, many CSR families, optional `CONFIG_KEXEC`, EDAC initcalls, internal/appended/passed DT blobs, and memblock.
- Integration role: this is the root of Octeon platform bring-up; other files mostly consume state established here.
- Risks: bootloader ABI assumptions are pervasive; memory setup mixes bootmem allocator results with memblock and has special exclusions for PCIe holes/crashkernel; many silicon errata workarounds are model-specific.
- Study notes: key reading order is `prom_init` -> `device_tree_init` -> `plat_mem_setup`; `sysinfo` becomes authoritative here, including CPU, IO, DRAM, MAC, board, and clock data.
