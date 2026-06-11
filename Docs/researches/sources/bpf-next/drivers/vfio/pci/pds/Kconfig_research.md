# Research: sources/bpf-next/drivers/vfio/pci/pds/Kconfig

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/Kconfig`
Purpose: build-time option for AMD/Pensando PDS VFIO PCI support with migration and logging. Important configuration: depends on `PDS_CORE && PCI_IOV`, selects `VFIO_PCI_CORE` and `IOMMUFD_DRIVER`. Integration role: enables a vendor VF migration driver layered on top of generic VFIO PCI core. Study note: dependency on `PCI_IOV` reflects VF-only operation.
