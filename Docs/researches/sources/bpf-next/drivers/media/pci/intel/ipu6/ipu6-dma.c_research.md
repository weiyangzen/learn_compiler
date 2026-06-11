# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-dma.c

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-dma.c`
- Purpose: implements IPU6-specific DMA memory allocation and SG mapping on top of the IPU6 MMU/IOMMU aperture rather than plain host DMA addresses.
- Important symbols: `ipu6_dma_alloc()` allocates pages, host-DMA maps them, maps them again into IPU6 IOVA space, vmaps them, and records `vm_info`; `ipu6_dma_free()` reverses that; `ipu6_dma_map_sg()`/`ipu6_dma_unmap_sg()` remap scatterlists into IPU6 IOVAs; sync helpers flush CPU cache lines.
- Dependencies: Linux page allocation, `dma_map_page_attrs`, IOVA allocator, `ipu6_mmu_map/unmap/iova_to_phys`, and `sys->mmu`.
- Integration role: core memory service used by firmware-comms buffers, package-directory creation, and firmware image mapping.
- Risks: cache maintenance is explicit and easy to miss; SG mapping rejects non-zero `sg->offset`; error returns are mixed (`ipu6_dma_map_sg()` returns `0` on allocation/map failure, not always negative); `vm_info` lookup is linear through `vma_list`.
- Study notes: the driver treats IPU6-visible DMA addresses as MMU IOVAs, not raw PCI DMA addresses; follow `ipu6_dma_alloc()` carefully to understand the two-layer mapping.
