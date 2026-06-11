# Research: sources/bpf-next/drivers/misc/rp1/rp1_pci.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/rp1/rp1_pci.c`
- Purpose: PCI bootstrap driver for RP1 that allocates MSI-X vectors, builds an IRQ domain over them, configures IRQ ACK/enable registers, and populates child platform devices from DT.
- Important symbols: `struct rp1_dev`, MSI-X register helpers `msix_cfg_set/clr`, IRQ chip callbacks, `rp1_chained_handle_irq()`, `rp1_domain_ops`, `rp1_probe/remove`.
- Dependencies: PCI MSI-X APIs, irqdomain/chained-IRQ framework, OF population, BAR1 MMIO window.
- Integration role: bridges a PCIe endpoint into a normal OF-described interrupt tree so RP1 subdevices can probe as platform devices.
- Risks: `rp1_chained_handle_irq()` derives `hwirq` from `desc->irq_data.hwirq & RP1_HW_IRQ_MASK`; correctness depends on MSI-X vector numbering matching 0..60. `pcie_irqds` is populated during IRQ-domain translation, so masking/unmasking assumes every mapped child IRQ has already been translated. Level-triggered IRQ ACK behavior is driver-managed via `MSIX_CFG_IACK_EN/IACK`.
- Study notes: bring-up sequence is: enable PCI -> map BAR1 -> allocate exactly `RP1_INT_END` MSI-X vectors -> create linear domain -> map each HWIRQ -> chain each PCI vector -> populate OF children.
