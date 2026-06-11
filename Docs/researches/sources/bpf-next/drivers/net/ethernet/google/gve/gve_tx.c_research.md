# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_tx.c

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_tx.c`
- Purpose: GQI TX datapath for normal skb transmit, XDP/XSK transmit, descriptor completion cleanup, and FIFO/QPL management when raw DMA is unavailable.
- Important symbols: FIFO subsystem (`gve_tx_fifo_init`, `gve_tx_alloc_fifo`, `gve_tx_free_fifo`), skb transmit paths (`gve_tx_add_skb_copy`, `gve_tx_add_skb_no_copy`, `gve_tx`), cleanup (`gve_clean_tx_done`, `gve_clean_xdp_done`, `gve_tx_poll`, `gve_xdp_poll`), XDP/XSK (`gve_xdp_xmit_gqi`, `gve_xdp_xmit_one`, `gve_xsk_tx_poll`).
- Dependencies: legacy descriptor ABI from `gve_desc.h`, queue resources/counters from `gve_main.c`, DMA mapping APIs, and XDP/XSK support.
- Integration role: normal netdev `ndo_start_xmit` for GQI mode and the TX side of XDP redirect/AF_XDP zero-copy; cleanup feeds queue wakeups and byte/packet stats used elsewhere.
- Risks: two transmit modes have very different failure surfaces: copy mode depends on FIFO space/alignment bookkeeping, while raw-addressing mode depends on DMA mapping success and unmap correctness; metadata descriptor insertion for `skb->l4_hash` changes descriptor count and cleanup indexing.
- Study notes: queue stopping is proactive via `gve_maybe_stop_tx`; completion polling uses event counters rather than descriptor ownership bits; XDP queue entries reuse the same ring object type but are cleaned via separate `xdp_frame`/XSK completion logic.
