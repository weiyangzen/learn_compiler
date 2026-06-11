# Research: sources/bpf-next/arch/powerpc/platforms/powernv/pci.h

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci.h`
- Purpose: shared internal header defining PowerNV PHB/PE data structures, flags, SR-IOV tracking state, and internal PCI/IOMMU helper prototypes.
- Important symbols/config: `enum pnv_phb_type`, `enum pnv_phb_model`, `struct pnv_ioda_pe`, `struct pnv_phb`, `struct pnv_iov_data`, PE flags `PNV_IODA_PE_*`, constants `MAX_M64_BARS`, `POWERNV_IOMMU_*`, helpers `pnv_pci_is_m64()` and `pnv_pci_is_m64_flags()`.
- Dependencies: Linux IOMMU, MSI bitmap, PCI core, platform-specific structs like `pci_controller`.
- Integration role: contract layer between `pci.c`, `pci-ioda.c`, `pci-sriov.c`, and `pci-ioda-tce.c`.
- Risks: several structures embed ownership/lifetime-sensitive pointers (`pdev`, `pbus`, `parent_dev`, `table_group`) that multiple code paths mutate; comments warn that resource flags alone cannot reliably classify M64 mappings.
- Study notes: `pnv_ioda_pe` is the key isolation object spanning PCI identification, DMA, MSI, and compound-PE relationships.
