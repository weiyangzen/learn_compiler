# Research: sources/bpf-next/drivers/iommu/iommu-sysfs.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommu-sysfs.c`
- Purpose: creates the global `iommu` sysfs class and the per-IOMMU device plumbing used by drivers to publish an IOMMU instance plus its managed-device links.
- Key symbols: `iommu_class`, empty `devices_attr_group`, `iommu_device_sysfs_add()`, `iommu_device_sysfs_remove()`, `iommu_device_link()`, `iommu_device_unlink()`.
- Dependencies: Linux device core, sysfs link helpers, `struct iommu_device`; the device object is heap-allocated here and freed through `release_device()`.
- Integration role: `iommu.c` uses `iommu_device_link()/unlink()` during probe/release so each managed device gets a back-link named `iommu`, while the IOMMU device gets entries under `devices/`.
- Risks: ownership is split across core device lifetime and sysfs links; failure paths rely on `put_device()` and explicit link rollback, so callers must pair add/remove correctly.
