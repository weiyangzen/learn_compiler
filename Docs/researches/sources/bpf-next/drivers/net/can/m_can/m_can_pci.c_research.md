# Research: sources/bpf-next/drivers/net/can/m_can/m_can_pci.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/m_can_pci.c`
Purpose: PCI glue for M_CAN, using BAR0 MMIO for both registers and FIFO memory. Key symbols are `struct m_can_pci_priv`, simple `iomap_*` accessors implementing `m_can_ops`, `m_can_pci_probe()/remove()`, Intel device IDs, fixed `M_CAN_CLOCK_FREQ_EHL`, and `irq_edge_triggered = true`. Integration role: allocates an `m_can_classdev`, wires PCI IRQ vectors/runtime PM, then delegates almost all controller behavior to `m_can_class_register()`. Risks: the fixed clock frequency assumption and edge-triggered interrupt semantics are transport-specific correctness points; study note: compare with platform glue to see why PCI sets `irq_edge_triggered` and wrapper interrupt control at `CTL_CSR_INT_CTL_OFFSET`.
