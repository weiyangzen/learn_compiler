# Research: sources/bpf-next/drivers/tty/serial/xilinx_uartps.c

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/xilinx_uartps.c`
- Purpose: Cadence/Xilinx PS UART driver for Zynq/ZynqMP-class hardware, with runtime PM, suspend/resume, console/earlycon, RS485, clock-rate change handling, optional GPIO-backed RTS, and modem-control support.
- Core private state is `struct cdns_uart`: pointers to the shared `uart_port`, functional and APB clocks, current baud, clock notifier, RXBS quirk flags, optional CTS override, optional RTS GPIO, RS485 timer state, and reset controller.
- Important configuration knobs: module params `rx_trigger_level` and `rx_timeout`; hardware supports up to 16 ports and 64-byte FIFOs. Quirk `CDNS_UART_RXBS_SUPPORT` enables per-byte RX status via `CDNS_UART_RXBS`, used for newer compatibles.
- RX path `cdns_uart_handle_rx()` drains FIFO until `SR_RXEMPTY`, translating framing/parity/overrun/break from either ISR bits or `RXBS`; TX path `cdns_uart_handle_tx()` fills FIFO and uses TX-empty interrupts to continue draining tty data. Interrupt handler acks ISR first, services TX, then RX unless RX is disabled.
- Baud programming is explicit and nontrivial: `cdns_uart_calc_baud_divs()` searches `BDIV`/`CD` pairs, optionally dividing the input clock by 8, and accepts the requested baud only if error is below 3%; `cdns_uart_set_termios()` resets TX/RX around divider changes.
- Integration role: platform driver probe allocates both `cdns_uart` and `uart_port`, fetches clocks and optional reset, registers the global `uart_driver` lazily on first instance, enables runtime PM/autosuspend, parses DT quirks, RS485 mode, and optional RTS GPIO, then adds the port.
- Power-management depth is high: serial-core PM callback, runtime suspend/resume, system suspend/resume, wakeup-aware console handling, and a clock-rate notifier that temporarily disables TX/RX around parent clock changes.
- Console support covers earlycon for multiple compatible strings and a full runtime console path keyed off a global `console_port`.
- Risks: the global `instances`/lazy `uart_register_driver()` pattern makes probe/remove ordering important. RS485 relies on hrtimer sequencing plus TX-empty interrupts, so race-sensitive changes around `start_tx`/`stop_tx` need care. `cts-override` bypasses hardware modem status entirely, which may surprise generic tty users.
- Study notes: this is the richest driver in the set for feature surface; most behavior pivots on `serial_core` callbacks plus explicit register-level reset/enable sequences.
