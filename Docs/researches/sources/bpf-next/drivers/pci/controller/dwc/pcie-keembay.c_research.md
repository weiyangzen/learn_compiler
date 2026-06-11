# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-keembay.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-keembay.c`
Intel Keem Bay glue supporting both RC and EP, with APB-side LTSSM/PLL/interrupt control, clock bring-up, external reset GPIO sequencing, and a special MSI chained handler because platform logic requires explicit interrupt-status clearing. Important symbols are `keembay_pcie_pll_init()`, `keembay_pcie_msi_irq_handler()`, `keembay_pcie_add_pcie_port()`, EP init/IRQ ops, and EPC features enforcing 64-bit-only BARs on BAR0/2/4. Integration role is mid-sized glue around the common DWC code; key risks are custom MSI ack semantics outside the generic DWC MSI block, RC-vs-EP split behavior in `start_link()`, and APB register dependencies not visible to the generic layer.
