# Research: sources/bpf-next/arch/mips/alchemy/board-gpr.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/board-gpr.c`
Board setup for the Trapeze ITS GPR (Au1550). It provides `get_system_type()`, `prom_putchar()`, reset/power-off hooks, and registers watchdog, flash, GPIO LEDs, GPIO-backed I2C, an LM83 I2C device, and a PCI host controller.

Important symbols are `gpr_reset`, `gpr_mtd_partitions`, `gpr_i2c_gpiod_table`, `gpr_map_pci_irq`, `gpr_pci_pd`, and the `arch_initcall`/`device_initcall` split between PCI and general device registration. Dependencies include Alchemy GPIO/UART helpers, platform devices, GPIO lookup tables, MTD physmap, and board-specific PCI wiring. Risks: GPIO numbers are hardcoded board contracts, the reset path spins forever after watchdog trigger, and PCI IRQ routing returns `0xff` for unsupported slot/pin combinations.
