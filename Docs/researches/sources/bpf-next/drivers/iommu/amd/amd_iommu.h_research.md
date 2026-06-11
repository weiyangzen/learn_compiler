# Research: sources/bpf-next/drivers/iommu/amd/amd_iommu.h

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/amd/amd_iommu.h`
- Purpose: internal AMD IOMMU driver interface header for cross-file prototypes, globals, feature helpers, and small inline utilities.
- Important symbols/configuration: declares interrupt thread handlers, log restart helpers, domain/SVA/IOPF/PPR entry points, page-flush helpers, IRQ-domain creation, and nested-domain allocation; exposes global knobs like `amd_iommu_guest_ir`, `amd_iommu_pgtable`, `amd_iommu_pgsize_bitmap`, `amd_iommu_hatdis`; inline helpers include `check_feature()`, `amd_iommu_v2_pgtbl_supported()`, `amd_iommu_gt_ppr_supported()`, SME-aware `iommu_virt_to_phys()/iommu_phys_to_virt()`, PCI SBDF helpers, and DTE reset composition in `amd_iommu_make_clear_dte()`.
- Dependencies: `linux/iommu.h` plus the large type universe from `amd_iommu_types.h`.
- Integration role: this is the internal contract that keeps the AMD driver split across multiple translation units.
- Risks: many helpers depend on global feature registers (`amd_iommu_efr`, `amd_iommu_efr2`) being initialized correctly. `amd_iommu_make_clear_dte()` restores cached IVHD flags, so clearing a DTE is intentionally not a zeroing operation.
- Study notes: start here to understand the driver’s public internal surface before diving into implementation files.
