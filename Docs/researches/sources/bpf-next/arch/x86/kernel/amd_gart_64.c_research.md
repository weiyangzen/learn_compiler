# Research: sources/bpf-next/arch/x86/kernel/amd_gart_64.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/amd_gart_64.c`
- Purpose: AMD64 GART-based DMA/IOMMU implementation used to remap DMA for devices that cannot directly address all system RAM.
- Important symbols/config: aperture bookkeeping `iommu_bus_base`, `iommu_size`, `iommu_pages`, `iommu_gatt_base`; allocation state `iommu_gart_bitmap`, `next_bit`, `need_flush`; DMA ops `gart_dma_ops`; options parser `gart_parse_options()`.
- Dependencies: AMD northbridge/GART helpers (`amd_nb_has_feature`, `amd_flush_garts`, `enable_gart_translation`), AGP backend/GATT table, DMA direct API, scatterlist helpers, syscore resume hooks.
- Integration role: supplies `dma_ops` for the platform when the AMD GART aperture is used as an IOMMU, including map/unmap for single buffers, SG lists, and coherent allocations.
- Risks: limited to `< 1TB` physical addresses; aperture exhaustion is handled poorly by necessity; lazy flush policy is globally serialized and hardware-sensitive; interaction with AGP/no-AGP modes and suspend resume is subtle.
- Study notes: follow the path `gart_iommu_init()` -> aperture discovery/setup -> bitmap allocator -> DMA ops. The SG code merges contiguous segments opportunistically and falls back to simpler mapping on overflow.
