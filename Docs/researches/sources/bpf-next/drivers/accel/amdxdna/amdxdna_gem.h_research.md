# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_gem.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_gem.h`
- Purpose: GEM object/type declarations and helper APIs for XDNA buffer management.
- Key symbols/config: `amdxdna_umap`, `amdxdna_mem`, `amdxdna_gem_obj`, `amdxdna_dev_bo_offset()`, `amdxdna_obj_dma_addr()`, and BO ioctl prototypes.
- Dependencies/integration: shared by ctx, GEM, IOMMU, and device-specific code.
- Risks/study notes: `amdxdna_obj_dma_addr()` switches between PASID UVA and DMA/IOVA address based on client mode, so any caller mixing these address spaces incorrectly will misprogram firmware.
