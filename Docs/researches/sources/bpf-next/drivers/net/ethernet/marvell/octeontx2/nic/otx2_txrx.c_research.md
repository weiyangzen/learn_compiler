# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.c`
- Purpose: hot-path packet TX/RX, NAPI polling, CQE parsing, SQE building, checksum/TSO/PTP handling, XDP/XSK transmit, and queue cleanup.
- Important symbols: `otx2_napi_handler()` multiplexes RX/TX CQ polling; `otx2_rcv_pkt_handler()` and `otx2_xdp_rcv_pkt_handler()` split normal SKB vs XDP receive; `otx2_sq_append_skb()` is the main TX entry; `otx2_sqe_add_*()` populate hardware subdescriptors.
- Dependencies: `otx2_struct.h` ABI, hardware ops in `pfvf->hw_ops`, DMA mapping helpers, Linux SKB/XDP/PTP APIs, optional CN10K IPsec static key, and XSK helpers from `otx2_xsk.c`.
- Integration role: this is the data plane shared by VF/PF/representor modes; higher-level drivers just choose queues and call into it.
- Risks: complex ownership rules around DMA mappings, page pools, XDP redirect, and TSO segmentation. Several paths mutate packet headers in place for offload setup; failures after partial setup must unwind correctly. RX error handling intentionally forwards some parser errors, so userspace-visible behavior depends on feature flags like `RXALL`.
- Study notes: read in order: CQ polling, RX fragment assembly, TX SQE construction, then cleanup paths. `otx2_set_txtstamp()` is the dense one-step PTP corner case.
