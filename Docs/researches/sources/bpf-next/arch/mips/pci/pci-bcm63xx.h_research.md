# Research: sources/bpf-next/arch/mips/pci/pci-bcm63xx.h

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-bcm63xx.h`
Purpose: small BCM63xx PCI interface header. Key symbols: `CARDBUS_PCI_IDSEL`, `PCIE_BUS_BRIDGE`, `PCIE_BUS_DEVICE`, extern `bcm63xx_*_ops`, and shared `pci_iospace_start`. Dependencies: BCM63xx CPU/IO/register headers and `bcm63xx_dev_pci.h`; consumed by bcm63xx PCI ops/init code. Risks/study notes: CardBus IDSEL is hard-coded and comments acknowledge collision risk if real hardware uses that slot.
