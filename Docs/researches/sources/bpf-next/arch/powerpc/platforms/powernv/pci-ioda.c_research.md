# Research: sources/bpf-next/arch/powerpc/platforms/powernv/pci-ioda.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci-ioda.c`
- Purpose: main PowerNV IODA PCI/PCIe implementation covering PHB discovery, PE allocation/configuration, MMIO segmentation, DMA window setup, MSI domains, EEH freeze handling, debugfs diagnostics, and controller ops.
- Important symbols/config: PE lifecycle (`pnv_ioda_alloc_pe/free_pe`, `pnv_ioda_configure_pe/deconfigure_pe`, `pnv_ioda_setup_dev_PE`, `pnv_ioda_setup_bus_PE`), DMA/TCE setup (`pnv_pci_ioda2_setup_dma_pe`, bypass handling), MSI domain plumbing (`pnv_msi_irq_chip`, `pnv_irq_domain_ops`), init entry `pnv_pci_init_ioda_phb()`, controller ops tables, flags like `PNV_IODA_PE_*`, model/type enums.
- Dependencies: OPAL PCI APIs for PE/PELTV/MMIO/DMA/MSI control, generic PCI core, IOMMU layer, OF PHB properties (`ibm,opal-phbid`, `ibm,opal-num-pes`, `ibm,opal-m64-window`, MSI ranges), EEH, debugfs.
- Integration role: this is the core platform PCI backend for IODA2/IODA3/NPU OpenCAPI PHBs. It binds firmware-defined segmentation and isolation concepts into Linux PCI buses/devices and DMA/MSI subsystems.
- Risks: state machine is large and highly interdependent; hotplug/EEH/SR-IOV paths reuse and mutate PE structures, so stale `pdn->pe_number` or device counts are a real concern; M64 window and bypass logic encode PHB-model-specific assumptions.
- Study notes: root and reserved PEs are pre-reserved; M64 resources can force PE selection/compound PEs; VFIO ownership paths explicitly tear down and later restore default DMA windows.
