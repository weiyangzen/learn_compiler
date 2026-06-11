# Research: sources/bpf-next/drivers/irqchip/Kconfig

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/Kconfig`
- Purpose: central Kconfig menu for irqchip drivers and related helper symbols.
- Important symbols/config: foundational switches like `IRQCHIP`, `IRQ_MSI_LIB`, GIC feature symbols, and many SoC/controller-specific booleans/tristates with dependency/select relationships.
- Dependencies/integration: drives which irqchip objects in `drivers/irqchip/Makefile` build, and also selects core IRQ/MSI infrastructure needed by those drivers.
- Study notes: this file is configuration topology more than implementation; useful for seeing which controllers imply hierarchy/MSI support.
