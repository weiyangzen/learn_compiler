# Research: sources/bpf-next/drivers/comedi/drivers/amplc_dio200_pci.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200_pci.c`
- PCI/PCIe front-end for Amplicon DIO200-family boards. Important symbols are the PCI board table `dio200_pci_boards[]`, BAR selection via `mainbar`, `dio200_pcie_board_setup()` writing `0x80` to BAR0+0x50 for FPGA bridge interrupt enable, and subsequent enabling of “enhanced” features through `amplc_dio200_set_enhance(dev, 1)`.
- Integration is straightforward after PCI enable/remap: it picks I/O or MMIO access based on BAR flags and then delegates to the common attach path with the shared IRQ. Risks/study notes: PCIe setup relies on board-specific magic registers and minimum BAR sizing assumptions; failures here would affect all later interrupt-driven behavior.
