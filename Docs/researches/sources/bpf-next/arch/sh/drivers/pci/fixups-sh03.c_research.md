# Research: sources/bpf-next/arch/sh/drivers/pci/fixups-sh03.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/fixups-sh03.c`
Purpose: IRQ routing for SH03 PCI devices and downstream bridge traffic. Key symbol: `pcibios_map_platform_irq()`. Risks/study notes: bus 0 uses slot-specific mapping, non-root buses collapse all pins mostly to one IRQ; invalid root-bus slots fall back to `evt2irq(0x240)` after logging.
