# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_txrx.h

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_txrx.h`
- Purpose: shared queue/ring/XDP/stat structure definitions and datapath-facing constants/prototypes.
- Important symbols/config: queue sizing defaults/minima, descriptor budgeting (`FBNIC_MAX_SKB_DESC`, `FBNIC_MAX_RX_PKT_DESC`), HDS threshold constants, `struct fbnic_pkt_buff`, `struct fbnic_queue_stats`, `struct fbnic_rx_buf`, `struct fbnic_ring`, `struct fbnic_q_triad`, and `struct fbnic_napi_vector`.
- Dependencies/integration: included by netdev and datapath code; queue mgmt ops and enable/disable/resource APIs are exported for lifecycle control.
- Risks/study notes: `struct fbnic_ring` is intentionally polymorphic via unions for TX/RX/BDQ/RCQ use. Study any field with care in context, especially `deferred_head`, `page_pool`, and `buffer` union members.
