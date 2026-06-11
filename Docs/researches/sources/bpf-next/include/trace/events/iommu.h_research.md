# Research: sources/bpf-next/include/trace/events/iommu.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/iommu.h`
- Purpose: traces IOMMU group membership, device-domain attachment, map/unmap operations, and page faults.
- Important symbols: reusable event classes `iommu_group_event`, `iommu_device_event`, and `iommu_error`, plus standalone `map` and `unmap`.
- Dependencies/integration: depends on device naming helpers (`dev_name`, `dev_driver_string`) and generic IOMMU call sites. Risk/study note: trace names `map`/`unmap` are generic inside the `iommu` system; consumers should always scope by subsystem.
