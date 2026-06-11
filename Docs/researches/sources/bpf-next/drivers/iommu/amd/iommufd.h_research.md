# Research: sources/bpf-next/drivers/iommu/amd/iommufd.h

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/iommufd.h`
Purpose: compile-time interface wrapper for AMD iommufd support.

Important symbols/configuration:
- Under `CONFIG_AMD_IOMMU_IOMMUFD`, declares `amd_iommufd_hw_info()`, `amd_iommufd_get_viommu_size()`, `amd_iommufd_viommu_init()`.
- Otherwise defines all three to `NULL`.

Dependencies:
- Consumers are expected to place these function pointers directly into ops tables.

Integration role:
- Lets `iommu.c` assign iommufd hooks unconditionally in `amd_iommu_ops` while compiling out the feature cleanly.

Risks:
- `NULL` macro substitution is only safe because these are used as optional callbacks, not called directly without checks.

Study notes:
- This header encodes feature presence as callback availability, not stubs returning `-EOPNOTSUPP`.
