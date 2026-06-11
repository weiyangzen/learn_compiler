# Research: sources/bpf-next/arch/sparc/kernel/pci_sun4v.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_sun4v.c`
- Purpose: sun4v virtual PCI host-bridge driver, DMA/IOMMU implementation, optional ATU/IOTSB support, MSI queue setup, and HV API negotiation.
- Important symbols: `iommu_batch_*()` batch page-list hypercalls per CPU; `dma_4v_*()` implements `dma_map_ops`; `pci_sun4v_iommu_init()` builds the legacy hypervisor-managed software map from `virtual-dma`; `pci_sun4v_atu_init()` allocates a 64-bit IOTSB-backed ATU aperture; `pci_sun4v_msiq_ops` provides sun4v MSI queue behavior; `pci_sun4v_probe()` negotiates HV API groups and installs `dma_ops`.
- Dependencies/config: heavy use of `pci_sun4v.h` hypervisor call wrappers, `sun4v_hvapi_register()`, OF `reg`, `virtual-dma`, `iommu-address-ranges`, `iommu-pagesizes`, NUMA node lookup, and generic IOMMU helpers.
- Integration role: matches `compatible = "SUNW,sun4v-pci"`, creates PBM/IOMMU/optional ATU state, sets `sun4v_pci_ops`, and becomes the DMA backend for the platform.
- Risks: ATU init failure is tolerated and silently downgrades to legacy 32-bit IOMMU; DMA mapping code assumes interrupt-disabled batching and relies on hypervisor return semantics; `DMA_ATTR_MMIO` path is intentionally rejected with a warning.
- Study notes: `vpci_versions` is negotiated from newest to oldest supported PCI HV interface; ATU is used only when device DMA mask exceeds 32 bits and `iommu->atu` exists.
