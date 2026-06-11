# Research: sources/bpf-next/arch/sh/drivers/pci/pci-sh4.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh4.h`
Purpose: shared SH4 PCI register definitions, bitfields, helper accessors, and backend declarations for SH7751/SH7780 families. Key symbols: `SH4_PCICR`, `SH4_PCIINT*`, `SH4_PCIAINT*`, `pci_write_reg()`, `pci_read_reg()`, `sh4_pci_ops`, `pci_fixup_pcic()`. Integration role: common ABI layer used by host controllers and board fixups. Study note: many later files program these registers directly through this header.
