# Research: sources/bpf-next/arch/arm/mach-socfpga/l2_cache.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-socfpga/l2_cache.c`
Initializes L2 ECC for legacy and Arria10 SoCFPGA variants by finding DT nodes, mapping ECC control blocks, and optionally using the System Manager to clear/enable IRQ masking. Integration depends on `sys_manager_base_addr` for Arria10; main risk is that failure paths are logged but non-fatal, so ECC may silently stay disabled.
