# Research: sources/bpf-next/arch/powerpc/include/asm/libata-portmap.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/libata-portmap.h`
PowerPC-specific libata mapping macros. `ATA_PRIMARY_IRQ(dev)` and `ATA_SECONDARY_IRQ(dev)` delegate to `pci_get_legacy_ide_irq(dev, channel)`. Integration role is to adapt generic ATA code to platform PCI legacy IRQ lookup. Risk/study note: behavior depends entirely on platform `machdep` implementation of legacy IDE IRQ mapping.
