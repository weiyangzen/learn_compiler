# Research: sources/bpf-next/arch/sh/drivers/pci/fixups-r7780rp.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/fixups-r7780rp.c`
Purpose: minimal IRQ routing for Highlander R7780RP PCI slots. Key symbol: `pcibios_map_platform_irq()` returning `evt2irq(0xa20) + slot`. Integration role: board hook used by generic PCI scan.
