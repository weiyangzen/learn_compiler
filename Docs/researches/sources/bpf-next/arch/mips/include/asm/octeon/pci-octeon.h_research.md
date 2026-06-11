# Research: sources/bpf-next/arch/mips/include/asm/octeon/pci-octeon.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/pci-octeon.h`
Purpose: Octeon-specific PCI/PCIe DMA and BAR layout constants plus IRQ mapping indirection. Important symbols: `CVMX_PCIE_BAR1_PHYS_BASE/SIZE`, `CVMX_PCIE_BAR1_RC_BASE`, `OCTEON_BAR2_PCI_ADDRESS`, `enum octeon_dma_bar_type`, `octeon_pcibios_map_irq`, `octeon_dma_bar_type`, and `octeon_pci_dma_init()`.

Dependencies/integration: sits between Octeon PCI host support and generic PCI/DMA code. Risks/study notes: BAR/DMA mapping type determines address translation semantics, so platform code must select the right `octeon_dma_bar_type` for PCI vs PCIe generation.
