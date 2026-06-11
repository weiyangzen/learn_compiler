# Research: sources/bpf-next/arch/arm/mach-spear/Kconfig

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/Kconfig`
Kconfig tree for ST SPEAr families, split into SPEAr13xx, SPEAr3xx, and SPEAr6xx with appropriate GIC/VIC/SCU/pinctrl selections. It is pure build configuration; study which families are mutually exclusive and which select DMA/clock primitives consumed later.
