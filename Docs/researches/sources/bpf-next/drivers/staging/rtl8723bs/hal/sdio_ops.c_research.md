# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/sdio_ops.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/sdio_ops.c`
- Purpose: low-level SDIO bus ops, address translation, aligned read/write helpers, local-register helpers, interrupt handling, Rx FIFO draining, and Tx free-page/OQT queries.
- Important symbols: `_cvrt2ftaddr`, `sdio_read{8,16,32,N}`, `sdio_write{8,16,32,N}`, `sdio_read_port`, `sdio_write_port`, `sd_int_hdl`, `sd_int_dpc`, `sd_recv_rxfifo`, `HalQueryTxBufferStatus8723BSdio`, `HalQueryTxOQTBufferStatus8723BSdio`.
- Dependencies/integration: plugs into the adapter I/O vtable via `sdio_set_intf_ops`; uses SDIO CMD52/CMD53 helpers, local interrupt registers, and hands completed Rx buffers to `rtl8723bs_recv_tasklet`.
- Risks/study notes: multiple paths fall back to CMD52 when MAC power is off or firmware is in PS mode; unaligned access is handled by bounce buffers; `sd_recv_rxfifo` can lose ownership of a dequeued `recv_buf` on read failure; interrupt DPC reads free-page registers but does not itself update the cached page counters.
