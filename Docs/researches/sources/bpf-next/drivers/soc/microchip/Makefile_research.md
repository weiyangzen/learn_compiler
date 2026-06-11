# Research: sources/bpf-next/drivers/soc/microchip/Makefile

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/microchip/Makefile`
- Purpose: object list for the Microchip SoC subtree.
- Important symbols: maps `CONFIG_POLARFIRE_SOC_IRQ_MUX` to `mpfs-irqmux.o`, `CONFIG_POLARFIRE_SOC_SYS_CTRL` to `mpfs-sys-controller.o`, and `CONFIG_POLARFIRE_SOC_SYSCONS` to the two syscon/MFD parent drivers.
- Integration role: mirrors the Kconfig split between IRQ mux, system controller, and syscon parents.
- Study notes: there is no library-style aggregation here; each feature is a standalone platform driver.
