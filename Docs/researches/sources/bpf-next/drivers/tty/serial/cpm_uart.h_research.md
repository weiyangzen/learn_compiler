# Research: sources/bpf-next/drivers/tty/serial/cpm_uart.h

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/cpm_uart.h`
- Shared CPM UART definitions: major/minor, FIFO counts/sizes, GPIO slot numbering, `UART_NR`, and the `struct uart_cpm_port` state carried by the core driver.
- Important symbols: `IS_SMC`, `FLAG_SMC`, `FLAG_CONSOLE`, `RX_NUM_FIFO/TX_NUM_FIFO`, BD/DPRAM-related fields, and GPIO indices `GPIO_CTS`..`GPIO_RI`.
- Dependencies/integration: pulls in `asm/cpm1.h` or `asm/cpm2.h` depending on config, and defines `DPRAM_BASE` from `cpm_muram_addr(0)`.
- Risks/study notes: `cpu2cpm_addr`/`cpm2cpu_addr` cast addresses and DMA handles to `u32`, so the implementation is tightly bound to 32-bit CPM address assumptions; both helpers `BUG()` on range mismatch, making buffer bookkeeping correctness critical.
