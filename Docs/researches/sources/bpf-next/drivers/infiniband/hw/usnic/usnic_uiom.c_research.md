# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom.c`
Purpose: user-I/O memory subsystem implementing pinned-user-memory registration and IOMMU mapping for usNIC. Important symbols: page pin/unpin (`usnic_uiom_get_pages`, `usnic_uiom_put_pages`), interval-based IOMMU map/unmap, `usnic_uiom_reg_get/release`, PD allocation/attach/detach, and device-list enumeration. Dependencies/integration: relies on IOMMU paging domains, interval-tree helpers, long-term page pinning APIs, and is the backing store for usNIC PD/MR management and VF sharing checks. Risks/study notes: this is the highest-risk code in the usNIC subset: pinned page accounting, interval diff/merge correctness, contiguous-PA coalescing, and attach/detach ordering all affect DMA safety; it also forces writable mappings as an Intel IOMMU workaround.
