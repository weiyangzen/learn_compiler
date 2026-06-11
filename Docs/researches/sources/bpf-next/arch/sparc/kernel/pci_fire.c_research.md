# Research: sources/bpf-next/arch/sparc/kernel/pci_fire.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_fire.c`
- Purpose: SUN4U FIRE PCIe host-controller driver with IOMMU, MSI queue management, hardware init, and platform-driver probe.
- Important symbols: `pci_fire_pbm_iommu_init()` programs FIRE IOMMU registers and enables translation; `pci_fire_msiq_ops` supplies MSI queue operations; `pci_fire_hw_init()` writes parity/reset/TLU/LPU/DMC/PEC registers; `pci_fire_pbm_init()` wires PBM state and scans the bus; `fire_probe()` allocates `pci_pbm_info` and `iommu`.
- Dependencies/config: built around `pci_impl.h`, `iommu_table_init()`, `sparc64_pbm_msi_init()`, `build_irq()`, OF `reg`/`portid`, and `CONFIG_PCI_MSI`.
- Integration role: controller-specific entry point for `compatible = "pciex108e,80f0"`, selecting `sun4u_pci_ops`, setting `config_space_reg_bits = 12`, and linking discovered PBMs into `pci_pbm_root`.
- Risks: many magic register constants with little abstraction; MSI queue storage is fixed at 512 KiB; IRQ controller selection in `pci_fire_msiq_build_irq()` is marked `XXX`; cleanup is probe-time only, with no remove path shown.
- Study notes: FIRE has no `virtual-dma` OF property here, so the driver hardcodes a 1 GiB DVMA aperture; MSI programming explicitly maps MSI numbers to event queues before enabling `MSI_MAP_VALID`.
