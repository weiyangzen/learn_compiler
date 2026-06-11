# Research: sources/bpf-next/arch/mips/cavium-octeon/dma-octeon.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/dma-octeon.c`
- Purpose: platform DMA address translation and SWIOTLB sizing for Octeon, especially around PCI/PCIe BAR windows and memory holes.
- Important symbols: multiple `octeon_*_phys_to_dma()` / `dma_to_phys()` strategies (`gen1`, `gen2`, `big`, `small`) selected by `octeon_pci_dma_init()` from `octeon_dma_bar_type`; exported `phys_to_dma()` / `dma_to_phys()` dispatch to PCI-specific ops; `plat_swiotlb_setup()` sizes and initializes SWIOTLB based on memory ranges, BAR limitations, and OHCI 32-bit constraints.
- Dependencies/integration: depends on Octeon PCI BAR constants/globals, memory-range iteration, SWIOTLB, and generic DMA-direct interfaces.
- Risks: translation rules are heavily address-range based and model-sensitive; incorrect BAR mode selection would break DMA; SWIOTLB sizing logic assumes specific hole semantics and may under/over-provision bounce buffers.
