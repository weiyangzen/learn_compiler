# Research: sources/bpf-next/drivers/tty/serial/ar933x_uart.c

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/ar933x_uart.c`
- Purpose: driver for the Atheros AR933x built-in UART, including GPIO-backed modem control and GPIO-assisted RS485 half-duplex support, published as `ttyATH`.
- Important symbols/config: `struct ar933x_uart_port` adds cached interrupt-enable state (`ier`), baud limits, clock handle, modem GPIO bundle, and optional RTS GPIO; baud generation is based on `scale`/`step` via `ar933x_uart_get_baud()` and `ar933x_uart_get_scale_step()`; `CONFIG_SERIAL_AR933X_CONSOLE` enables console and poll hooks.
- Dependencies: platform bus, OF alias `serial`, clock API, `serial_mctrl_gpio`, TTY/serial core, optional RS485 GPIO handling through `gpiod_set_value()`.
- Integration role: probe resolves line number from DT alias, maps registers, enables the UART clock, computes supported baud range, initializes modem/RS485 GPIOs, and registers the port with serial core; IRQ path acknowledges separate RX-valid and TX-empty sources; console path uses direct polled MMIO.
- Risks: half-duplex RS485 is implemented in software by disabling RX interrupts, toggling RTS GPIO, waiting for TX completion, flushing RX FIFO, then restoring RX, so timing depends on GPIO and busy-wait loops; the driver only supports `CS8` and one stop bit; if no `rts-gpio` is present RS485 is silently downgraded; clock remains enabled for the device lifetime after probe.
- Study notes: follow `ar933x_uart_set_termios()`, `ar933x_uart_tx_chars()`, and `ar933x_uart_interrupt()` to understand the whole runtime model.
