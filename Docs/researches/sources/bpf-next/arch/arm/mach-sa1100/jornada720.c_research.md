# Research: sources/bpf-next/arch/arm/mach-sa1100/jornada720.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/jornada720.c`
Jornada720 machine description: maps Epson framebuffer/control regions, registers SA1111/SSP/kbd/touchscreen platform devices, defines flash partitions/VPP control, and wires machine callbacks through `MACHINE_START`. Key integration points are `jornada720_init()`, `jornada720_map_io()`, `jornada720_mach_init()`, gpiod lookup tables, and `sa11x0_register_mtd()`; risks include hardcoded magic TUCR/GPIO clock toggling, board-doc-derived register values, and static flash partitioning.
