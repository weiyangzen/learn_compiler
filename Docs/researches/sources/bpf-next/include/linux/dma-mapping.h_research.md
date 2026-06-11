# Research: sources/bpf-next/include/linux/dma-mapping.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-mapping.h`
Purpose: primary driver-facing DMA mapping API. It defines DMA attributes, `DMA_MAPPING_ERROR`, mapping/allocation/sync functions, IOVA helpers, convenience wrappers, mask/segment helpers, and noncontiguous/page-based allocation helpers.

Important symbols: all `DMA_ATTR_*` flags, `struct dma_iova_state`, core APIs like `dma_map_page_attrs()`, `dma_alloc_attrs()`, `dma_sync_*()`, `dma_set_mask*()`, `dma_alloc_noncontiguous()`, `dma_alloc_pages()`, wrapper macros like `dma_map_single`, and alignment/group helpers like `__dma_from_device_group_begin/end`. Dependencies include `struct device`, pages, scatterlists, the direction enum, and optional IOMMU-DMA support.

Integration role: nearly every DMA-capable driver uses this layer to translate CPU-visible memory into device-visible DMA addresses and back, including cache maintenance and mask negotiation. Risks are numerous: config-dependent stubs when `CONFIG_HAS_DMA` is off, vmalloc memory is explicitly rejected by `dma_map_single_attrs()`, sync requirements depend on device coherency and build options, and attributes like `DMA_ATTR_MMIO`, `DMA_ATTR_REQUIRE_COHERENT`, and `DMA_ATTR_CC_SHARED` materially change correctness assumptions.

Study notes: this file is the operational face of the DMA subsystem; many subtleties are encoded in small inline wrappers and comments rather than large structures.
