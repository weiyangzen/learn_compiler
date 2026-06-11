# Research: sources/bpf-next/drivers/iommu/amd/iommufd.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/iommufd.c`
Purpose: AMD-specific iommufd bridge exposing hardware info and virtual-IOMMU container initialization.

Important symbols/configuration:
- `amd_iommufd_hw_info()` allocates and returns `struct iommu_hw_info_amd` when type is default or AMD-specific.
- `amd_iommufd_get_viommu_size()` returns `VIOMMU_STRUCT_SIZE(struct amd_iommu_viommu, core)`.
- `amd_iommufd_viommu_init()` initializes `gdomid_array`, records the parent protection domain, installs `amd_viommu_ops`, and links the vIOMMU into `pdom->viommu_list`.
- `amd_iommufd_viommu_destroy()` removes the list entry and destroys the xarray.

Dependencies:
- iommufd kernel API, AMD domain types from `amd_iommu.h`/`amd_iommu_types.h`, xarray/list primitives.

Integration role:
- Supplies `amd_iommu_ops.hw_info`, `.get_viommu_size`, and `.viommu_init`.
- Establishes the per-vIOMMU `gdomid_array` later used by `nested.c` to map guest domain IDs to host domain IDs.

Risks:
- `user_data` is accepted but unused in init; future ABI growth must preserve this safely.
- Parent domain linkage is lock-protected only for list insertion/removal; consumers must obey `pdom->lock`.

Study notes:
- Small but important glue layer. Its main meaning is enabling nested/iommufd features, not standalone hardware control.
