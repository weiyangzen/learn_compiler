# Research: sources/bpf-next/drivers/tty/serial/pch_uart.c

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/pch_uart.c`
- Purpose: PCI UART driver for Intel EG20T / ROHM-LAPIS PCH-style UARTs, with optional DMA offload, debugfs register dumping, console support, DMI-based UART clock overrides, and suspend/resume hooks.
- Important state: `struct eg20t_port` carries UART core state plus PCI/MMIO metadata, FIFO geometry, trigger configuration, DMA channels/descriptors/slave params, software RX buffer, and IRQ name; `drv_dat[]` maps PCI IDs to port type and line number.
- Hardware abstraction: many `pch_uart_hal_*` helpers isolate line setup, FIFO setup/reset, interrupt masking, modem status, LSR/IIR reads, and break control; FIFO trigger levels are derived from actual FIFO size via `trigger_level_*` tables.
- Interrupt/data path: `pch_uart_interrupt()` loops on IID and dispatches RX line status, RX data/timeout, TX empty, and modem status; PIO RX uses `handle_rx_to()`, PIO TX uses `handle_tx()`, while DMA paths use `dma_handle_rx()` / `dma_handle_tx()` and completion callbacks to advance xmit FIFO and re-enable interrupts.
- Integration role: `pch_uart_init_port()` allocates per-port state on PCI probe, decides FIFO size from `PORT_PCH_*LINE`, enables MSI, seeds port defaults, optionally reads `clock-frequency` from OF, creates a debugfs `uartN_regs` file, and registers with serial core; the module also registers a PCI driver and a `uart_driver`.
- Dependencies: PCI core, debugfs, DMA engine plus `linux/pch_dma.h`, DMI tables for board-specific clocks, optional console poll/console paths, and serial core helpers such as `uart_fifo_get`, `uart_xmit_advance`, `uart_write_wakeup`.
- Risks/study notes: DMA setup/error handling is intricate and partially manual (`sg_tx_p` allocation, `dma_map_sg`, coherent RX buffer); `pch_uart_verify_port()` doubles as a user-triggered DMA mode toggle, which is unusual for a verify callback; driver mixes legacy PCI APIs, MSI enablement, and board-specific clocks, so bring-up bugs can come from platform data as much as from UART logic.
