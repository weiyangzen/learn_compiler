# Research: sources/bpf-next/drivers/tty/serial/rsci.c

Source group: `group-003386-01eff32783bd`
Grouped report: `Docs/researches/groups/group-003386-01eff32783bd_research.md`

## `sources/bpf-next/drivers/tty/serial/rsci.c`
Purpose: Renesas RSCI backend for the shared SH-SCI serial framework. It provides register definitions, UART ops, console/poll hooks, FIFO RX/TX handlers, and SoC-specific `sci_of_data` descriptors for multiple RSCI variants.

Important symbols/configuration:
- Raw register access helpers: `rsci_serial_in/out`.
- Key UART ops: `rsci_set_termios`, `rsci_start_tx`, `rsci_stop_tx`, `rsci_receive_chars`, `rsci_transmit_chars`, `rsci_break_ctl`, `rsci_tx_empty`.
- `rsci_set_termios` programs `CCR0..CCR4`, `FCR`, and FIFO trigger levels; it only supports asynchronous FIFO mode and explicitly notes 9-bit data is unsupported.
- Per-SoC configuration comes from:
  - `of_rsci_rzg3e_data`
  - `of_rsci_rzg3l_data`
  - `of_rsci_rzt2h_data`
  each binding `type`, `uart_ops`, `port_ops`, and `sci_port_params`.
- Common SCI integration points are `struct sci_port_ops rsci_port_ops` and `struct uart_ops rsci_uart_ops`.

Dependencies/integration:
- Strongly coupled to the Renesas SH-SCI common layer via `serial_sci.h`, `sh-sci-common.h`, `sci_startup/shutdown/pm`, `sci_port_enable/disable`, `sci_scbrr_calc`, `scix_early_console_setup`, and GPIO modem-control helpers.
- Exports earlycon bindings for specific compatibles when `CONFIG_SERIAL_SH_SCI_EARLYCON` is enabled.

Risks:
- Baud selection logic currently evaluates only the standard functional clock path (`SCI_FCK`) even though variables imply a broader search; visible code does not explore alternate clocks.
- `rsci_set_mctrl()` only handles loopback; no general modem output control beyond hardware-managed flow control.
- RX handler uses `tty_buffer_request_room` repeatedly and falls back to dummy reads/flag clears when buffers are full; this avoids lockup but can silently drop data under pressure.
- Break control directly toggles transmit enable and serial break I/O bits, so sequencing bugs could affect TX state.

Study notes:
- Best read together with the SH-SCI common layer, but this file alone clearly shows the RSCI-specific register model and how it plugs into generic SCI hooks.
- The `sci_port_params` blocks are the ABI/config surface for SoC differences: FIFO size, error mask/clear, sampling-rate mask, and common register offsets.
