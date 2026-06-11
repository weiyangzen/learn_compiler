# Research: sources/bpf-next/include/uapi/linux/iommufd.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/iommufd.h`
Purpose: large UAPI contract for `/dev/iommu`-style iommufd object management, IO address spaces, hardware page tables, vIOMMU/vDEVICE/vEVENTQ, dirty tracking, cache invalidation, and fault handling. Important symbols: `IOMMUFD_TYPE`, command enum `IOMMUFD_CMD_*`, ioctl structs/macros like `IOMMU_IOAS_ALLOC`, `IOMMU_HWPT_ALLOC`, `IOMMU_GET_HW_INFO`, `IOMMU_HWPT_INVALIDATE`; most structs start with `size` and reserve zeroed extension fields for forward/backward compatibility. Dependencies/integration: relies on `<linux/ioctl.h>` and fixed-width/aligned UAPI types, and is consumed by VMM/VFIO/IOMMU userspace that must pass exact binary layouts, endian-sensitive payloads, and type-specific blobs. Risks/study notes: ABI is dense and stateful; many fields are conditional on flags or object kind, several arrays are user pointers with in/out lengths, and semantics differ between kernel-managed vs user-managed HWPTs, so map object lifecycles and per-ioctl invariants before reading implementation.
