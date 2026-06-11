# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.c`
- Purpose: main TX/RX datapath for `hibmcge`, including DMA mapping, page-pool-backed RX, TX completion recycling, NAPI pollers, and ring allocation/teardown.
- Important symbols: `hbg_net_start_xmit()` posts one-buffer TX descriptors; `hbg_napi_tx_recycle()` frees completed TX buffers via a writeback state field; `hbg_napi_rx_poll()` syncs RX pages, builds recycled SKBs, validates descriptors, and GROs packets; `hbg_ring_init()`/`hbg_ring_uninit()` allocate coherent rings and NAPI/page-pool state.
- Dependencies/integration: uses `hbg_hw_set_tx_desc()`/`hbg_hw_fill_buffer()`, descriptor definitions, tracepoint `trace_hbg_rx_desc`, netdev queue helpers, and interrupt re-enable from `hbg_hw_irq_enable()`.
- Risks/study notes: memory ordering is explicit around `ntu`/`ntc` and descriptor writeback state; RX ring length is doubled relative to FIFO depth to overlap refill and processing; only simple linear TX is visible here, with checksum offload inferred from SKB headers.
