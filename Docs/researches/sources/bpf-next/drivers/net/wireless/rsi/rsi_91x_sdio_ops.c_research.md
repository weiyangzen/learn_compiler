# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_sdio_ops.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_sdio_ops.c`
- Purpose: SDIO RX-side operational helpers: slave-register setup, interrupt-driven receive loop, packet fetch, and hardware queue/buffer status monitoring.
- Important symbols/config: `rsi_sdio_master_access_msword()`, RX thread entry `rsi_sdio_rx_thread()`, `rsi_process_pkt()`, `rsi_init_sdio_slave_regs()`, `rsi_rx_handler()`, `rsi_sdio_check_buffer_status()`, `rsi_sdio_determine_event_timeout()`.
- Integration role: this is the active SDIO datapath after probe. Interrupt handler in `rsi_91x_sdio.c` only wakes the RX thread; this file reads interrupt status, acknowledges bits, drains pending packets, and kicks the TX scheduler when buffers free up.
- Dependencies: `rsi_read_pkt()` for frame parsing, register I/O from `rsi_91x_sdio.c`, and shared `struct rsi_91x_sdiodev` counters/flags from `rsi_sdio.h`.
- Risks: `rsi_rx_handler()` loops until it reads zero interrupt status, so any stuck interrupt bit can starve work. Buffer-full heuristics use a static `counter`, making behavior cross-call and effectively global within the function.
- Study notes: this file is key for understanding host/firmware backpressure. Follow `PKT_BUFF_AVAILABLE`, `FW_ASSERT_IND`, and `MSDU_PKT_PENDING` handling.
