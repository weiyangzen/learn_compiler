# Research: sources/bpf-next/drivers/iommu/iommufd/viommu.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/viommu.c`
- Purpose: implements vIOMMU-, vdevice-, and hardware-queue-related object lifecycle and ioctl handlers.
- Important symbols: `iommufd_viommu_alloc_ioctl()` allocates a driver-sized `struct iommufd_viommu`, validates device support via `iommu_ops`, binds it to a nesting-parent paging HWPT, and lets the driver initialize type-specific state; `iommufd_vdevice_alloc_ioctl()` creates a per-device virtual device attached to a vIOMMU; `iommufd_hw_queue_alloc_ioctl()` allocates a hardware queue backed by pinned, physically contiguous guest memory.
- Dependencies: requires device `iommu_ops` callbacks such as `get_viommu_size`, `viommu_init`, `get_hw_queue_size`, and `hw_queue_init_phys`; relies on access-internal APIs to pin queue memory from the nesting-parent IOAS; uses object helpers from the core and device/group locking from other iommufd subsystems.
- Integration role: this is the bridge from generic iommufd object management into driver-defined virtual-IOMMU and HW queue extensions. The core allocates and refcounts the objects, while the IOMMU driver provides the type-specific behavior.
- Safety checks: `viommu` allocation rejects `IOMMU_VIOMMU_TYPE_DEFAULT`, requires a `nest_parent` paging HWPT, and validates driver-reported object sizes; vdevice allocation enforces same physical IOMMU instance and one vdevice per `idev`; HW queue allocation checks nonzero length, overflow, and contiguous underlying PFNs.
- Risks: several paths rely on “driver bug” checks via `WARN_ON_ONCE`, especially size contracts and mandatory ops population. `iommufd_hw_queue_alloc_phys()` pins guest pages and insists they are physically contiguous; failure after pinning must unwind access attachment and page pins exactly.
- Study notes: the most interesting flow is HW queue setup, because it combines internal access pinning, IOAS mapping assumptions, and driver callback initialization.
