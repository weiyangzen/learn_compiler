# Research: sources/bpf-next/drivers/iommu/tegra-smmu.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/iommu/tegra-smmu.c`
- Purpose: Tegra memory-controller-backed SMMU driver implementing Linux IOMMU domain allocation, attach/detach, 4K page-table mapping, TLB/PTC maintenance, probe/remove, and debugfs visibility.
- Important symbols: `struct tegra_smmu`, `struct tegra_smmu_as`, `struct tegra_pd`/`tegra_pt`; register macros like `SMMU_CONFIG`, `SMMU_TLB_*`, `SMMU_PTC_*`; paging helpers `iova_pd_index()`, `iova_pt_index()`, `tegra_smmu_set_pde()`, `tegra_smmu_set_pte()`.
- Dependencies/integration: uses generic IOMMU core (`iommu_device_register`, domain ops, groups, fwspec), Tegra MC metadata (`tegra_mc`, `tegra_mc_client`, SWGROUP tables from SoC descriptors), DMA mapping APIs for page tables, DT `iommus` parsing, and optional `debugfs`.
- Behavior notes: ASIDs are bitmap-managed; attach walks all firmware IDs, prepares the address space, then enables each SWGROUP/client bit. Mapping is a software-managed two-level 1024x1024 page table with per-PDE refcounts and explicit cache/TLB/PTC flushes.
- Risks/study notes: `tegra_smmu_domain_free()` has a visible `TODO` and does not free page directory/page tables; default domain is forced to identity despite paging support; address-space setup rejects DMA addresses outside `pfn_mask`; concurrency relies on `smmu->lock` plus per-domain spinlock, so map/unmap lifetime is worth studying.
