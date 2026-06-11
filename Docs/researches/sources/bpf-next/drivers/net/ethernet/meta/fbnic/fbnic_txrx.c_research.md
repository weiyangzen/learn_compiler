# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_txrx.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_txrx.c`
- Purpose: core datapath implementation for TX, RX, XDP, NAPI, queue allocation, DMA/page-pool management, interrupt rearming, queue enable/disable, flush, and runtime queue restart.
- Important symbols/config: TX path (`fbnic_xmit_frame_ring`, offload/timestamp mapping, completion cleaning), RX path (`fbnic_clean_rcq`, XDP execution, checksum/hash/timestamp population), ring/resource management (`fbnic_alloc_napi_vectors/resources`, `fbnic_enable/disable/fill/flush`), and queue mgmt ops for dynamic RX queue memory replacement.
- Dependencies/integration: deeply tied to `fbnic_netdev`, PTP time cache (`fbnic_ts40_to_ns()`), page-pool/XDP APIs, BQL/netdev queue APIs, and register layouts from `fbnic_csr.h`.
- Risks/study notes: multiple ring types share `struct fbnic_ring`, so behavior depends on flags and doorbell offset. High-risk logic includes descriptor accounting, partial cleanup around timestamps/XDP_TX, page-pool bias accounting, and idle polling/flush recovery.
