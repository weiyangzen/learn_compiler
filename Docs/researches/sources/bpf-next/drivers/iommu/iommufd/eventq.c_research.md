# Research: sources/bpf-next/drivers/iommu/iommufd/eventq.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/eventq.c`
- Purpose: implements fd-backed asynchronous queues for page faults (`IOMMUFD_OBJ_FAULT`) and virtual-IOMMU events (`IOMMUFD_OBJ_VEVENTQ`).
- Key symbols: `iommufd_auto_response_faults()`, fault read/write file ops, `iommufd_fault_alloc()`, `iommufd_fault_iopf_handler()`, `iommufd_veventq_alloc()`, common `iommufd_eventq_init()` and poll/release helpers.
- Dependencies: anon inodes, wait queues, `iopf_group` delivery/response APIs, attach handles to recover the `iommufd_device`, and `viommu` event-queue registration.
- Integration role: provides the user-visible async ABI for page-request handling and virtualized IOMMU notifications.
- Risks: read/write protocols are strict about record sizing and non-seekable behavior; fault destruction auto-responds outstanding requests with `INVALID`, so userspace must drain and reply promptly.
- Study note: vEVENTQ uses a synthetic `lost_events_header` instead of allocating a full payload when the queue is full or allocation fails.
