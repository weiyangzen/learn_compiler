# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_iommu.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_iommu.c`
- Purpose: optional forced-IOVA mode that bypasses SVA/PASID addressing and manually maps BOs or temporary buffers into an IOMMU domain.
- Key symbols/config: `force_iova` module param, `amdxdna_iommu_map_bo/unmap_bo`, `amdxdna_iommu_alloc/free`, `amdxdna_iommu_init/fini`.
- Dependencies/integration: used by GEM open/free and message-buffer allocation paths; initialization attaches a paging domain to the device group only when `force_iova` is true.
- Risks/study notes: `amdxdna_iommu_map_bo()` checks `abo->type != AMDXDNA_BO_DEV_HEAP && abo->type != AMDXDNA_BO_SHMEM`, but this snippet defines other BO type names elsewhere, so type compatibility should be verified; mapping failures after IOVA allocation depend on correct unwind.
