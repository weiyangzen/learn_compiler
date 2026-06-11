# Research: sources/bpf-next/arch/arm/mach-orion5x/board-rd88f5182.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/board-rd88f5182.c`
Purpose: DT board-specific PCI IRQ wiring for the Marvell RD-88F5182 NAS reference design. It configures GPIO IRQ pins in `rd88f5182_pci_preinit()`, maps slot/pin combinations in `rd88f5182_pci_map_irq()`, and registers a `subsys_initcall` PCI setup. Integration role: complements generic Orion PCI code with board routing details. Risks/study: manual GPIO request/error handling is duplicated and board-specific.
