# Research: sources/bpf-next/drivers/gpib/include/quancom_pci.h

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/include/quancom_pci.h`
Tiny Quancom PCI helper header defining the IRQ control/status register and its clear/enable bits. Its integration role is limited to the Quancom branch in the Ines PCI driver. Important behavioral detail: any write clears the interrupt.
