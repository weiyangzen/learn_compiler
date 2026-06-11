# Research: sources/bpf-next/drivers/tty/serial/sifive.c

Source group: `group-003388-0c8666129489`
Grouped report: `Docs/researches/groups/group-003388-0c8666129489_research.md`

## `sources/bpf-next/drivers/tty/serial/sifive.c`
Purpose: driver for the non-8250 SiFive UART v0 block. It exposes a simple FIFO/watermark UART through serial core, with clock-rate notifier support and nbcon console support.

Important symbols/configuration:
- Register interface is compact: `TXDATA`, `RXDATA`, `TXCTRL`, `RXCTRL`, `IE`, `IP`, `DIV`.
- FIFO depths are compile-time constants: `SIFIVE_TX_FIFO_DEPTH = SIFIVE_RX_FIFO_DEPTH = 8`.
- Driver-visible constraints are explicit in comments and code: only 8-bit words, no parity, no break, no flow control, no modem signals.
- `struct sifive_serial_port` extends `uart_port` with cached interrupt-enable state `ier`, `baud_rate`, `clk`, `clk_notifier`, and `console_line_ended`.

Dependencies and integration:
- Uses serial core, OF platform probing, clock framework, earlycon, and console/nbcon hooks.
- `sifive_serial_probe()` allocates one port per DT alias ID, maps MMIO, enables the clock, registers a clock-rate notifier, sets TX/RX control defaults, installs IRQ, and calls `uart_add_one_port()`.
- Early console support is OF-declared for both `"sifive,uart0"` and `"sifive,fu540-c000-uart"`.

Key flow:
- TX/RX helpers are small and direct: `__ssp_transmit_chars()` uses `uart_port_tx_limited()`, `__ssp_receive_chars()` drains up to FIFO depth and pushes directly to the TTY flip buffer.
- Interrupt handler reads `IP`; `RXWM` triggers receive draining, `TXWM` triggers transmit draining.
- `sifive_serial_set_termios()` enforces supported framing, updates stop bits and divisor, and toggles RX enable according to `CREAD`.

Risks/quirks:
- `SIFIVE_SERIAL_DIV_MASK` references `SIFIVE_SERIAL_IP_DIV_SHIFT`, which is not defined in the visible file. The mask does not appear to be used, but it is a visible macro inconsistency.
- `sifive_serial_tx_empty()` always returns `TIOCSER_TEMT`; it does not inspect FIFO or shifter state.
- RX watermark is set to 0 in hardware setup, TX watermark to 1; behavior relies on SiFive IP semantics rather than generic UART assumptions.
- Clock notifier deliberately stalls on `PRE_RATE_CHANGE` by waiting for FIFO drain plus one worst-case frame time, so cpufreq/clock transitions can block on active console traffic.

Study notes:
- This is a good minimal serial-core driver example with little legacy baggage.
- The split between `__ssp_early_*` and normal helpers shows how earlycon support can reuse the same MMIO model.
- The console path uses `CON_NBCON` and tracks whether the previous line ended with newline to force separation in atomic/threaded write modes.
