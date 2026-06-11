# Research: sources/bpf-next/arch/sh/drivers/pci/Makefile

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/Makefile`
Purpose: selects SH PCI/PCIe core files, SoC backends, and board fixups. Key config: common core always includes `common.o pci.o`; CPU subtype picks `pci-sh7751.o`, `pci-sh7780.o`, or `pcie-sh7786.o`; board configs add fixup files. Integration role: build matrix connecting generic PCI core with host-controller and board routing code.
