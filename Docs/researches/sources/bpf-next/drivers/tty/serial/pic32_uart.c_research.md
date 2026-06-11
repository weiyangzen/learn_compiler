# Research: sources/bpf-next/drivers/tty/serial/pic32_uart.c

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/pic32_uart.c`
- Purpose: platform/DT UART driver for Microchip PIC32 integrated serial blocks, exposing one `uart_driver` with up to 6 ports and supporting three separate IRQ lines per UART (fault/RX/TX).
- Important state: `struct pic32_sport` wraps `uart_port` with port index, three IRQ numbers/names, TX IRQ enable tracking, optional CTS GPIO, clock, and device pointer; register access uses PIC32 set/clear shadow addressing through `PIC32_SET()` / `PIC32_CLR()`.
- Core behavior: `pic32_uart_startup()` enables the peripheral clock, clears MODE/STA, seeds default baud, requests three IRQs with `IRQ_NOAUTOEN`, configures RX/TX interrupt thresholds, enables UART RX only initially, and leaves TX IRQ disabled until needed.
- Data path: RX work happens in `pic32_uart_do_rx()`, which drains up to FIFO depth, handles overrun by clearing `OERR`, maps parity/frame errors to tty flags, and pushes the flip buffer; TX work in `pic32_uart_do_tx()` fills the hardware FIFO from `xmit_fifo` and disables TX IRQ when the queue empties.
- Configuration: `pic32_uart_set_termios()` rewrites stop bits, parity, optional hardware flow-control pin mode, forces 8-bit characters, programs `BRG`, updates timeout, and re-enables the UART after a masked reconfiguration.
- Integration role: DT alias `serial` provides line index; probe obtains MMIO resource, three IRQs, clock, optional CTS GPIO, then registers the port; console support is compiled in separately and can keep the clock prepared temporarily.
- Risks/study notes: startup/shutdown must keep three IRQ allocations and clock state consistent; TX stop waits for `TRMT`, so misbehaving hardware can stall callers; flow control support is asymmetric in visible code, using only CTS GPIO status while register programming toggles UART pin modes.
