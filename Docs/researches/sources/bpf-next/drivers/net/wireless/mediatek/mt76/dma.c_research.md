# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/dma.c

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/dma.c`
- Purpose: generic mt76 DMA backend implementing TXWI/RXWI caches, queue allocation/reset, skb enqueue/dequeue, RX page-pool refill, NAPI polling, cleanup, and WED/NPU/RRO-specific descriptor handling.
- Important symbols/config: `mt76_dma_attach`, `mt76_dma_alloc_queue`, `mt76_dma_tx_queue_skb`, `mt76_dma_rx_fill`, `mt76_dma_rx_poll`, `mt76_dma_cleanup`, plus internal helpers for `txwi` caches, magic counters, token-based RX reclaim, fragment assembly via `q->rx_head`, and `struct mt76_queue_ops mt76_dma_ops`.
- Dependencies/integration/risk/study: depends on `dma.h` register/descriptor macros, page pool, driver callbacks (`tx_prepare_skb`, `rx_skb`, `rx_check`, `rx_rro_*`), WED/NPU hooks, and NAPI/netdev infrastructure. It is the reusable queue engine beneath many mt76 chips. Risk is high because descriptor semantics vary by queue type, cleanup/reset paths must preserve DMA/token correctness, and fragment reassembly interacts with page-pool lifetime; study normal RX first, then WED RRO and NPU branches.
