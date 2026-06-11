# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_common.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_common.c`
- Purpose: shared ICSSG Ethernet datapath support for DMA channel setup/cleanup, NAPI TX/RX processing, SKB/XDP/AF_XDP transmit and receive, hardware timestamp handling, and suspend/resume helpers.
- Important symbols: TX/RX channel lifecycle (`prueth_init_tx_chns()`, `prueth_init_rx_chns()`, cleanup/reset helpers), datapath (`icssg_ndo_start_xmit()`, `emac_tx_complete_packets()`, `emac_rx_packet()`, `emac_rx_packet_zc()`), XDP helpers, and timestamp conversion via `icssg_ts_to_ns()`.
- Configuration: uses K3 UDMA glue and CPPI5 host descriptors, page pools for normal RX, XSK pools for zero-copy RX/TX, multiple TX channels/flows, and firmware-specific timestamp formats (`SR1` vs non-`SR1`).
- Dependencies: `k3_udma_glue`, `k3_cppi_desc_pool`, page_pool, XDP/AF_XDP, remoteproc/PRUSS APIs, PHY/OF helpers, and `icssg_prueth.h`.
- Integration role: shared implementation layer underneath ICSSG netdev drivers. It centralizes queueing, completion, refill, timestamping, and common netdev ops helpers.
- Risks: memory ownership is complex across skb, page_pool pages, XDP frames, and XSK buffers; queue-stop/wake behavior depends on descriptor pool accounting; TX timestamp cookie management is finite and can temporarily reject more hardware timestamp requests.
- Study notes: the important split is normal RX/TX versus zero-copy RX/TX. Follow descriptor ownership carefully: descriptor pool object, DMA mapping, software metadata (`struct prueth_swdata`), then completion/free path.
