# Research: sources/bpf-next/drivers/iommu/iommufd/device.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/device.c`
- Purpose: core iommufd device management, including binding devices to an `iommufd_ctx`, tracking per-`iommu_group` state, attaching/replacing/detaching HW page tables and PASIDs, managing reserved IOVA/MSI setup, exposing access objects, and reporting hardware info to userspace.
- Key symbols: module param `allow_unsafe_interrupts`, `struct iommufd_attach`, `iommufd_get_group()`, `iommufd_device_bind()/unbind()`, `iommufd_hw_pagetable_attach()/detach()`, `iommufd_device_attach()/replace()/detach()`, access APIs, and `iommufd_get_hw_info()`.
- Dependencies: IOMMU core ownership APIs (`iommu_device_claim_dma_owner`, attach-handle APIs, PASID APIs), `io_pagetable` reserved-region enforcement, PCI ATS/PASID/PRI queries, and internal object/refcount helpers from `iommufd_private.h`.
- Integration role: this is the main bridge from iommufd object IDs and userspace operations to physical devices, groups, domains, and page-table attachments.
- Risks: many lifetimes interlock across `ictx`, `iommufd_group`, `iommufd_device`, `iommufd_hw_pagetable`, and attach handles; the design depends on careful xarray reservation/store sequencing and mutex ordering.
- Security/study notes: MSI isolation is enforced unless `allow_unsafe_interrupts` overrides it; group attachment is shared once per `(group,pasid)` while per-device reserved IOVA state is still maintained individually, which is central to understanding multi-device group behavior.
