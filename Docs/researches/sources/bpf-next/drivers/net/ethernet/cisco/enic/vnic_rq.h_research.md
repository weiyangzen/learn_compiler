# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rq.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rq.h`
Purpose: RQ MMIO layout, buffer metadata, queue traversal/posting helpers, and public API.
Important symbols/configuration: `struct vnic_rq_ctrl`; `struct vnic_rq_buf` includes DMA/page/skb metadata, index, descriptor pointer, and page-pool-related `offset/truesize`. Inline helpers manage avail/used counts, next descriptor/index, posting with periodic `posted_index` doorbells (`VNIC_RQ_RETURN_RATE` default `0xf`), servicing to a completion index, and fill loops.
Dependencies/integration: generic RQ code and ENIC RX code both consume this header.
Risks: `vnic_rq_post()` only updates `posted_index` every 16 descriptors by default; callers must ensure hardware is eventually doorbelled during low-traffic or partial fills through index pattern progression.
Study notes: unlike WQ posting, RQ posting rate-limits MMIO writes, which matters for performance analysis.
