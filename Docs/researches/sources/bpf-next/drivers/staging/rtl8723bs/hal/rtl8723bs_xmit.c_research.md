# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723bs_xmit.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723bs_xmit.c`
- Purpose: SDIO transmit-side scheduling and aggregation: queue `xmit_frame`s, pack them into `xmit_buf`s, enforce FIFO/OQT space, and write them to SDIO ports.
- Important symbols: `rtw_sdio_wait_enough_TxOQT_space`, `rtl8723_dequeue_writeport`, `xmit_xmitframes`, `rtl8723bs_xmit_buf_handler`, `rtl8723bs_xmit_thread`, `rtl8723bs_mgnt_xmit`, `rtl8723bs_hal_xmit`.
- Dependencies/integration: relies on HAL FIFO/OQT status queries, `rtl8723b_update_txdesc`, the SDIO write-port op, and xmit queue management from the core driver.
- Risks/study notes: aggregation and coalescing run in large critical sections; error handling around first-frame coalesce failure leaves subtle `priv_data` ownership paths; return values are non-obvious (`rtl8723_dequeue_writeport` returns “queue empty” truthiness, not status); management beacons bypass the pending queue and write directly.
