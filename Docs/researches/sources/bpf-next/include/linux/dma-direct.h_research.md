# Research: sources/bpf-next/include/linux/dma-direct.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-direct.h`
Purpose: internal helpers for the direct DMA-mapping backend and IOMMU code. It handles DMA-range translations, encryption-aware phys<->DMA conversion, capability checks, and allocation entry points.

Important symbols: `struct bus_dma_region`, `translate_phys_to_dma()`, `translate_dma_to_phys()`, `dma_range_map_min/max()`, `phys_to_dma[_unencrypted]()`, `dma_to_phys()`, `force_dma_unencrypted()`, `dma_capable()`, and the `dma_direct_*` allocation/support prototypes. Dependencies include `device.dma_range_map`, SWIOTLB, memblock PFN state, and memory-encryption helpers.

Integration role: low-level DMA code uses this as the common translation layer when a device is not behind a more complex IOMMU mapping scheme. Risks: translation loops silently return `DMA_MAPPING_ERROR` or `(phys_addr_t)-1` on missing mappings, capability checks depend on masks and RAM-vs-non-RAM distinction, and encryption behavior changes based on arch configuration.

Study notes: this header is explicitly not for ordinary drivers; it encodes backend internals and architecture hooks.
