# Research: sources/bpf-next/drivers/iommu/s390-iommu.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/s390-iommu.c`
- Purpose: s390 PCI IOMMU backend using zPCI multi-level translation tables, IOAT registration, reserved aperture management, and per-device refresh commands.
- Important symbols: `struct s390_domain`, table alloc/walk/update helpers (`dma_walk_*`, `dma_update_cpu_trans`), attach flows `s390_iommu_attach_device` and `blocking_domain_attach_device`, flush paths `s390_iommu_flush_iotlb_all`, `s390_iommu_iotlb_sync`, `s390_iommu_iotlb_sync_map`, and init helpers `zpci_init_iommu`, `s390_iommu_init`.
- Configuration and behavior: only 4K mappings are supported; domain origin type is chosen among `RTX`, `RSX`, `RFX` based on aperture size and device capabilities; supports blocked domain always, and identity domain only for RTR-capable devices (`s390_iommu_rtr_ops`).
- Dependencies: deep coupling to `asm/pci_dma.h` zPCI primitives (`zpci_register_ioat`, `zpci_refresh_trans`, etc.), DMA-IOMMU helpers, RCU lists, and PCI-only devices.
- Integration role: unlike the other drivers, a device-local hardware object (`zpci_dev`) already exists and this file mainly manages translation tables plus registration of their physical root in the platform/hypervisor.
- Risks: table creation uses lockless `cmpxchg` races heavily and requires exact understanding of entry validity/type bits; failure modes around IOAT registration intentionally suppress some hardware/device removal errors and leave recovery to later device reset or teardown; aperture handling mutates `zdev->end_dma` during domain allocation.
- Study notes: the blocked-domain-first attach pattern is central: every domain switch first blocks DMA, then attempts IOAT registration, so failure leaves the device safely blocked rather than partially translated.
