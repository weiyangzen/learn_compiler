# Research: sources/bpf-next/drivers/mmc/core/sdio_uart.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_uart.c`
Purpose: sample/full driver for SDIO UART/GPS-class functions, implemented as a tty driver with sleeping SDIO register access instead of 8250 spinlock-style access. Important symbols: `struct sdio_uart_port`, `sdio_uart_irq()`, `sdio_uart_activate()/shutdown()`, tty ops such as `sdio_uart_write()`, `sdio_uart_set_termios()`, probe/remove hooks, and `sdio_uart_driver`. Dependencies: SDIO client API (`sdio_enable_func`, `sdio_claim_irq`, read/write helpers), tty core, kfifo, modem/UART register definitions, and tuple parsing from the SDIO core for GPS devices. Integration role: concrete consumer of the SDIO function bus and client API, demonstrating function lifecycle, IRQ handling, and register I/O. Risks: recursion avoidance depends on `in_sdio_uart_irq`; port teardown must carefully order tty and SDIO locking; class `SDIO_CLASS_UART` is stubbed out with `-ENOSYS`, while GPS-class tuple 0x91 parsing is required for actual operation. Study notes: the driver uses the SDIO host lock as its serialization primitive, which is the key architectural difference from normal UART drivers.
