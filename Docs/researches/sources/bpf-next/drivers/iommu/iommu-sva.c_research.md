# Research: sources/bpf-next/drivers/iommu/iommu-sva.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/iommu-sva.c`
Purpose: Generic subsystem helpers for Shared Virtual Addressing: bind/unbind devices to an `mm`, allocate/manage PASIDs, own SVA domain lifetime, and provide a generic IOPF worker for page faults into CPU page tables.

Important symbols/configuration: Global `iommu_sva_lock`, `iommu_alloc_mm_data()`, `iommu_sva_bind_device()/unbind_device()/get_pasid()`, `iommu_sva_handle_mm()`, `iommu_sva_iopf_handler()`, `iommu_sva_domain_alloc()`, and `iommu_sva_invalidate_kva_range()`.

Dependencies/integration/risks/study notes: Depends on per-device IOMMU ops (`domain_alloc_sva`), global PASID management, attach handles, MMU notifier invalidation, and the generic IOPF queueing layer. Binding reuses existing SVA domains per-mm where possible; unbind destroys the domain when the last device reference drops. Risks include PASID lifetime versus mm teardown, lock ordering around `iommu_sva_lock`, and the current fault handler’s simple success/invalid policy with no richer retry semantics.
