# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_fdma.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_fdma.c`
Purpose: LAN969x FDMA implementation using page-pool-backed RX and DMA-mapped SKBs for TX. Important symbols: RX alloc path uses `page_pool_create()` plus `lan969x_fdma_rx_dataptr_cb()`; `lan969x_fdma_napi_poll()` drains RX, reuses/reloads DCBs, and clears completed TX buffers; `lan969x_fdma_xmit()` expands head/tailroom for IFH/FCS, maps DMA, and records PTP state in `sparx5_tx_buf`. Dependencies/integration: plugs into `lan969x_ops`, relies on shared FDMA descriptor helpers, shared IFH/PTP parsing, and page-pool DMA APIs. Risks/study notes: TX cleanup leaves PTP SKBs alive for timestamp completion, so timestamp queue handling must free them elsewhere; RX path assumes `build_skb()` over page-pool pages and exact IFH/FCS layout; deinit frees coherent memory before destroying page-pool pages, which is fine but worth tracing during error unwinds.
