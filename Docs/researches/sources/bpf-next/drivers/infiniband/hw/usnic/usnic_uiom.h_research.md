# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom.h`
Purpose: UIOM public types and APIs. Important symbols: limits (`USNIC_UIOM_MAX_*`), `usnic_uiom_pd`, `usnic_uiom_reg`, `usnic_uiom_chunk`, and APIs for PD allocation, device attach/detach, device-list enumeration, and registration release. Dependencies/integration: imported by verbs and QP-group code to associate VFs with a protection domain and register userspace memory. Risks/study notes: the types expose the design: one IOMMU domain per PD, tracked devices per PD, and chunked scatterlists for pinned pages.
