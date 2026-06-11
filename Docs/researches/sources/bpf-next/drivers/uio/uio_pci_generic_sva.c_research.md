# Research: sources/bpf-next/drivers/uio/uio_pci_generic_sva.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/uio/uio_pci_generic_sva.c`
- Purpose: generic UIO PCI driver variant that binds device access to the calling process address space through IOMMU SVA/PASID.
- Important symbols: `struct uio_pci_sva_dev`, `uio_pci_sva_open()`, `uio_pci_sva_release()`, `iommu_sva_bind_device()`, `iommu_sva_get_pasid()`, `pasid` sysfs attribute.
- Dependencies/integration: uses PCI enable, 64-bit DMA mask, MSI/MSI-X allocation, UIO mappings for PCI memory BARs, and IOMMU SVA APIs; exposes PASID through `dev_groups`.
- Risks/study notes: visible lifetime handling is suspect because `devm_kzalloc()` is paired with explicit `kfree()` in error/remove; `remove()` releases PCI regions even though probe never requested them; IRQ handler always reports `IRQ_HANDLED`; no visible IRQ-vector teardown.
