# Research: sources/bpf-next/drivers/iommu/sprd-iommu.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/sprd-iommu.c`
- Purpose: simple Unisoc/Spreadtrum IOMMU driver with a flat 4K page table covering a fixed 256MB aperture, plus basic register programming for EX/VAU hardware variants.
- Important symbols: `struct sprd_iommu_device`, `struct sprd_iommu_domain`, hardware setup helpers `sprd_iommu_first_vpn/vpn_range/first_ppn/default_ppn/hw_en`, domain ops `sprd_iommu_attach_device/map/unmap/iova_to_phys`, and sync hooks `sprd_iommu_sync_map/sync`.
- Configuration and behavior: single supported page size (`SZ_4K`); two IP versions distinguished by version register; page table size is derived from the fixed domain geometry; a coherent “protect page” is programmed as the default PPN for faulting accesses.
- Dependencies: DMA coherent allocation, optional gate clock, OF translation, and Linux IOMMU core.
- Integration role: each device stores its `sprd_iommu_device` in `dev_iommu_priv`; attach allocates one flat page table per domain, programs base/range/default registers, and enables hardware.
- Risks: no explicit TLB invalidation granularity beyond writing all-ones to the update register; no fault IRQ handling is present in this file, so translation failures appear to rely on hardware redirecting to the protect page; `sprd_iommu_remove()` does not disable the optional clock before unregistering/freeing resources.
- Study notes: the implementation is notably simpler than the others because page tables are direct arrays of PPNs indexed by VPN within a fixed-size aperture.
