# Research: sources/bpf-next/arch/arm/mach-shmobile/pm-rcar-gen2.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/pm-rcar-gen2.c`
R-Car Gen2 PM bootstrap code that copies a reset vector into on-chip SRAM, programs CA7/CA15 boot address registers, deasserts resets, and enables APMU suspend integration. Dependencies are DT CPU inspection, hardcoded reset register block `RST`, and shared boot-vector symbols; risks include reserved-memory alignment requirements, boot-ROM fallback logic, and privileged register assumptions.
