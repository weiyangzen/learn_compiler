# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.h`
- Purpose: TX-side DPMAIF descriptor definitions and exported TX control API.
- Important symbols: `struct dpmaif_drb` hardware descriptor, `DRB_HDR_*` and `DRB_MSG_*` bitfields, `struct dpmaif_drb_skb` software bookkeeping for DMA address/SKB/flags, `DPMAIF_TX_DEFAULT_QUEUE`.
- Dependencies/integration: Shared by TX implementation and upper netdev layer; depends on `t7xx_hif_dpmaif.h` for queue/control types and Linux DMA/SKB types.
- Risks/study notes: `dpmaif_drb_skb.index` is a 13-bit field, matching the current 6144-entry ring but tightly coupled to `DPMAIF_DRB_LIST_LEN`. Any ring-size growth must recheck this packing.
