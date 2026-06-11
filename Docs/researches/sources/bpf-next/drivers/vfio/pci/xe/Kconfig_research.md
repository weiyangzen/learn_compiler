# Research: sources/bpf-next/drivers/vfio/pci/xe/Kconfig

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/xe/Kconfig`
- Purpose: Kconfig entry for an Intel Xe-specific VFIO PCI driver.
- Important configuration: `XE_VFIO_PCI` depends on `DRM_XE && PCI_IOV` and selects `VFIO_PCI_CORE`.
- Integration role: declares that the Xe-specific driver extends generic VFIO PCI with migration uAPI for Intel Graphics SR-IOV VFs supported by Xe.
- Study notes: this file only exposes build-time availability; no implementation details are present in the provided subset.
