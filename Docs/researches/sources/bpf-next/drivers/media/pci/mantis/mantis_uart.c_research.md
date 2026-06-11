# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_uart.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_uart.c`
- **Purpose/integration:** UART-based remote-control receiver. `mantis_uart_init()` programs baud/parity/byte count from `hwconfig`, enables RX interrupt handling via `MANTIS_INT_IRQ1`, and `mantis_uart_work()` drains the FIFO and passes assembled scancodes to rc-core.
- **Risks/study notes:** IRQ1 is masked in the top-half and re-enabled only at the end of workqueue processing, so dropped wakeups would stall IR. `mantis_uart_read()` treats 6-bit chunks packed into a larger scancode; board-specific `bytes` in `hwconfig` determine that framing.
