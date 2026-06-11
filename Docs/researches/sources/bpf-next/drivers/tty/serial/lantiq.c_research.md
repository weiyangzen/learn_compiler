# Research: sources/bpf-next/drivers/tty/serial/lantiq.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/lantiq.c`
- Purpose: Serial driver for Lantiq/Intel ASC UART blocks, including normal serial ports, console support, and earlycon support.
- Important symbols: `struct ltq_uart_port`, `struct ltq_soc_data`, `lqasc_pops`, `lqasc_probe()`, IRQ handlers `lqasc_tx_int()`, `lqasc_rx_int()`, `lqasc_err_int()`, shared-IRQ path `lqasc_irq()`.
- Dependencies/configuration: Platform/DT driven via `ltq_asc_match`; SoC-specific IRQ wiring comes from `soc_data_lantiq` vs `soc_data_intel`. Uses clocks `"freq"` and `"asc"` or legacy Lantiq clock helpers. Console code is under `CONFIG_SERIAL_LANTIQ_CONSOLE`.
- Integration role: Probe picks line number from DT alias or fallback heuristic, wires MMIO and clocks, then registers with serial core. TX/RX/error handling is mostly direct register manipulation around FIFO and status bits.
- Risks: `lqasc_rx_int()` holds `ltq_port->lock` while calling `lqasc_rx_chars()`, which itself pushes flip buffers; that is functional but broad lock coverage. `lqasc_rx_chars()` calls `tty_flip_buffer_push()` once inside the RX loop and again after the loop if any character was read, which is unusual and may be inefficient. `lqasc_stop_tx()`, `lqasc_set_mctrl()`, and `lqasc_break_ctl()` are stubs.
- Study notes: Termios handling is conventional but hardware-specific: divider is derived from `uart_get_divisor()`, then halved minus one because the ASC uses an additional fixed divide-by-2 path.
