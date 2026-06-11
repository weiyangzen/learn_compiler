# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio_txrx.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/sdio_txrx.c`
- Purpose: SDIO data-plane engine for RX/TX batching, quota accounting, interrupt parsing, and deferred worker-driven IO.
- Important symbols/integration: `mt76s_rx_handler`, `mt76s_rx_run_queue`, `mt76s_tx_run_queue`, `mt76s_txrx_worker`, `mt76s_sdio_irq`, `mt76s_txqs_empty`; it depends on parsed `mt76s_intr`, `sdio_readsb/writesb`, scheduling quotas in `dev->sdio.sched`, and generic `drv->rx_skb` / `tx_status_data` hooks. Risks/study notes: quota logic is central to forward progress, RX length parsing trusts device-provided descriptors, and interrupt masking/unmasking is manual around the worker loop, so missed wakeups or quota starvation would be hard failure modes.
