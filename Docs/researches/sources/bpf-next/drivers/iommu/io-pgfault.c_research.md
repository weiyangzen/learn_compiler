# Research: sources/bpf-next/drivers/iommu/io-pgfault.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgfault.c`
Purpose: Generic IOMMU subsystem page-fault queueing and grouping layer that routes device page requests to attached domain handlers and manages fault-param lifetime.

Important symbols/configuration: `iopf_get_dev_fault_param()`, `iopf_group_alloc()`, `iommu_report_device_fault()`, `iopf_group_response()`, `iopf_queue_add_device/remove_device/flush_dev/discard_partial/alloc/free()`, and `find_fault_handler()`.

Dependencies/integration/risks/study notes: Sits between low-level IOMMU drivers and domain-specific handlers such as SVA/nested flows. Grouping by `grpid` plus deferred handling of non-last-page requests is a key semantic detail. Risks are lifetime complexity around `fault_param` refs/RCU, abort handling when grouping fails, and the fallback path that sends `IOMMU_PAGE_RESP_INVALID` if no valid handler exists.
