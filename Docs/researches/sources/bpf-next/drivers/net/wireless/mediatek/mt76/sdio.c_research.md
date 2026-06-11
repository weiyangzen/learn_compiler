# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio.c`
- Purpose: common SDIO bus helpers for `mt76`, covering register access, mailbox-based pre-MCU access, SDIO HW init, queue allocation, worker setup, and queue cleanup.
- Important symbols/integration: `mt76s_rr/wr/rmw`, `mt76s_hw_init`, `mt76s_alloc_rx_queue`, `mt76s_alloc_tx`, `mt76s_init`, `mt76s_deinit`; it depends on `sdio_func`, mailbox registers from `sdio.h`, `readx_poll_timeout`, and generic `mt76_worker`/queue APIs. Risks/study notes: mailbox accesses are synchronous and host-claimed, `mt76s_wr_rp/rd_rp` ignore the `base` argument and use `data->reg` directly, and TX/RX progress relies on cooperating worker threads rather than NAPI/URB completion.
