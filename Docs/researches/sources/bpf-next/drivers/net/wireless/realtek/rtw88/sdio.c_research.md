# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/sdio.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sdio.c`
- Purpose: SDIO HCI implementation, including register I/O, indirect access, IRQ handling, RX/TX FIFO movement, deep power-save gating, and SDIO probe/remove lifecycle.
- Important symbols: direct/indirect register access helpers (`rtw_sdio_read8/16/32`, `write8/16/32`, `rtw_sdio_indirect_*`), FIFO TX/RX paths (`rtw_sdio_write_port`, `rtw_sdio_rxfifo_recv`), interrupt handler `rtw_sdio_handle_interrupt`, HCI ops table `rtw_sdio_ops`, and exported lifecycle hooks `rtw_sdio_probe/remove/shutdown`.
- Dependencies: Linux SDIO/MMC host APIs, workqueues/SKB queues, common TX/RX helpers, firmware/C2H handling, chip page-size/CPU-type knowledge, and power-save logic.
- Integration role: this is the SDIO transport backend used by chips such as RTL8822CS; it adapts generic core read/write/TX/RX operations onto SDIO function 1 semantics.
- Risks: many concurrency-sensitive host-claim decisions rely on `irq_thread == current`; indirect I/O has timeout/retry behavior and power-off exceptions for 8822C. RX draining deliberately continues after read errors to keep card buffer state sane.
- Study notes: understand `rtw_sdio_use_direct_io()` and the split between direct bus-space access and indirect register windows first; that explains most SDIO-specific complexity.
