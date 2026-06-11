# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/uncompress.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/uncompress.h`
Early decompressor UART output support that probes UART3, then UART1, then UART2 for enabled transmit capability and emits bytes directly. It reuses SA1100 register offsets/macros with `IOMEM(x)` overridden to plain identity, and the main risk is that it assumes the bootloader has already initialized one port correctly.
