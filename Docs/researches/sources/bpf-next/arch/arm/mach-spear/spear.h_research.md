# Research: sources/bpf-next/arch/arm/mach-spear/spear.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/spear.h`
Address/mapping constant header for SPEAr families, defining physical and virtual bases for UART, DMA, sysctl, SRAM, SCU, L2CC, and related blocks. It is the hardware namespace underpinning the rest of the SPEAr sources; study note is that many macros are family-conditional and mix raw integers with `IOMEM()` values.
