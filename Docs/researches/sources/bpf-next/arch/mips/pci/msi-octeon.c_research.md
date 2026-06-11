# Research: sources/bpf-next/arch/mips/pci/msi-octeon.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/msi-octeon.c`
- Purpose: Octeon MSI allocator and interrupt controller integration.
- Key symbols/config: allocation state lives in `msi_free_irq_bitmask` and `msi_multiple_irq_bitmask`; `arch_setup_msi_irq()` allocates aligned MSI blocks based on requested queue size, writes device MSI message address/data, and programs `PCI_MSI_FLAGS_QSIZE`. `arch_teardown_msi_irq()` frees contiguous allocations. `octeon_msi_initialize()` wires logical IRQs to PCI/PCIe MSI receiver registers and requests the top-level MSI interrupt lines.
- Dependencies/integration: depends on Octeon CSR definitions, `octeon_dma_bar_type`, logical IRQ constants (`OCTEON_IRQ_MSI_BIT0`...), generic MSI core hooks, and the irqchip API.
- Risks/study notes: allocation failure path degrades to one IRQ, then panics if still exhausted. Several paths panic on invalid teardown/setup state. PCI vs PCIe masking semantics differ sharply: PCIe supports per-bit mask/unmask, legacy PCI effectively does not.
