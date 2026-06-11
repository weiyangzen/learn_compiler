# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/dxe.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/dxe.c`
- Purpose: DMA Transfer Engine backend for WCN36XX. Manages TX/RX descriptor rings, coherent BD pools, IRQ handling, BMPS-aware TX kick, RX skb recycling, TX ack timeout, and flush/deinit.
- Important symbols: `wcn36xx_dxe_alloc_ctl_blks()`, `wcn36xx_dxe_init_descs()`, `wcn36xx_dxe_tx_frame()`, `wcn36xx_dxe_rx_frame()`, `reap_tx_dxes()`, `wcn36xx_irq_tx_complete()`, `wcn36xx_irq_rx_ready()`, `wcn36xx_dxe_tx_flush()`, `wcn36xx_dxe_init()/deinit()`.
- Dependencies/config: WCN36XX register/memory constants from unseen headers, DMA API, IRQ API, Qualcomm SMEM state, mac80211 TX status APIs.
- Integration role: Hardware data-path engine under the WCN36XX driver. TX/RX queues, completion IRQs, and power-state signaling all converge here.
- Risks: Ring management is concurrency-heavy with per-channel spinlocks and DMA ordering barriers (`dma_rmb`, `dma_wmb`, `wmb`). TX descriptors come in BD/SKB pairs; ring-full detection stops all mac80211 queues. TX ack tracking is single-slot (`wcn->tx_ack_skb`), so completion ordering assumptions matter. RX allocation failure reuses old skb and drops the just-received packet.
- Study notes: Low-priority TX in BMPS does not poke the DXE register; it toggles Qualcomm SMEM state bits instead. RX rings are pre-filled with skbs and ownership flips on descriptor valid bits.
