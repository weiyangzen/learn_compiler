# Research: sources/bpf-next/drivers/tty/serial/timbuart.c

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/timbuart.c`
- Purpose: platform UART driver for the Timberdale FPGA UART, wired into Linux `serial_core` as a single-port `uart_driver` exposing `ttyTU*`.
- Core state lives in `struct timbuart_port`: embedded `uart_port`, TX/RX servicing `tasklet`, cached interrupt-enable state `last_ier`, and a `usedma` switch that currently keeps the tasklet on the non-DMA path.
- Register interactions are MMIO against offsets/macros from `timbuart.h`; TX/RX flow is interrupt-driven but split into a top half (`timbuart_handleinterrupt`) that disables device IRQs and a tasklet (`timbuart_tasklet`) that drains/fills FIFOs and reprograms `TIMBUART_IER`.
- Important UART ops: `timbuart_startup` flushes RX, clears ISR, enables RX/CTS interrupts, then requests the shared IRQ; `timbuart_set_termios` maps requested baud to the nearest supported entry in `baudrates[]` via `get_bindex`; `timbuart_handle_{tx,rx}_port` maintain interrupt masks explicitly.
- Integration role: registered as a `platform_driver` named `"timb-uart"`; probe allocates one `timbuart_port`, binds resources/IRQ from the platform bus, registers the global `uart_driver`, and adds one port.
- Dependencies: Linux platform bus, `serial_core`, tasklets, tty flip buffer API, MMIO helpers, and resource management via `request_mem_region`/`ioremap`.
- Risks: `uart_register_driver()`/`uart_unregister_driver()` are done per-probe/per-remove even though `timbuart_driver` is global and `.nr = 1`; this design assumes one device instance and would not scale cleanly. TX accounting appears incomplete in `timbuart_tx_chars()` because bytes written are not visibly added to `port->icount.tx`.
- Study notes: CTS change handling is explicit (`CTS_DELTA` interrupt plus `uart_handle_cts_change`); RX is always re-enabled in the tasklet; `usedma` is present but unused in probe, so visible behavior is strictly programmed-I/O.
