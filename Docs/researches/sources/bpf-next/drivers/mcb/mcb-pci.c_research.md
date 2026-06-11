# Research: sources/bpf-next/drivers/mcb/mcb-pci.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/mcb-pci.c`
- PCI carrier for MCB. It enables the PCI device, maps BAR0, parses the Chameleon table, overrides per-child IRQ resolution to the PCI IRQ line, and then publishes MCB child devices.
- Key symbols: `mcb_pci_probe()` is the main bring-up path; `mcb_pci_get_irq()` supplies carrier IRQs to child drivers through `mcb_bus->get_irq`; PCI IDs cover MEN and Altera vendor IDs with the same Chameleon device ID.
- Risks/study notes: I/O-mapped PCI BARs are explicitly unsupported; like the LPC driver, it initially maps only `CHAM_HEADER_SIZE` and only remaps when the detected table is smaller, so oversized tables would be a concern; child IRQ granularity is flattened to the parent PCI IRQ.
