# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_wq.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_wq.c`
Purpose: ENIC transmit completion handling, including CQ decode differences for extended WQ rings, DMA unmap/free, and queue wakeups.
Important symbols/configuration: `enic_wq_cq_desc_dec()` decodes CQ `completed_index`, using a 14-bit mask when `ext_wq` is true (`cq->ring.size > ENIC_MAX_WQ_DESCS_DEFAULT`). `enic_free_wq_buf()` chooses `dma_unmap_single()` for SOP descriptors and `dma_unmap_page()` otherwise, then frees the skb on EOP-owned buffer. `enic_wq_service()` locks a queue, drains completed WQ entries with `vnic_wq_service()`, and wakes the netdev subqueue when descriptor availability crosses `MAX_SKB_FRAGS + ENIC_DESC_MAX_SPLITS`.
Dependencies/integration: uses generic `vnic_wq` and `vnic_cq`, ENIC queue stats, and Linux TX queue stop/wake APIs.
Risks: `ext_wq` is inferred from ring byte size, not an explicit hardware capability field, so descriptor-count/descriptor-size mismatches would affect completion decode. Completion handling assumes queue index in CQ is trustworthy.
Study notes: this file is the TX-side peer of `enic_rq.c`; the main ENIC-specific logic is completion-index width handling and skb lifetime cleanup.
