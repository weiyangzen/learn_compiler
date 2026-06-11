# Research: sources/bpf-next/drivers/tty/serial/lpc32xx_hs.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/lpc32xx_hs.c`
- Purpose: High-speed UART driver for NXP LPC32xx SoCs, with console support and platform-device registration for up to three ports.
- Important symbols: `struct lpc32xx_hsuart_port`, register helpers/macros `LPC32XX_HSUART_*`, RX/TX helpers `__serial_lpc32xx_rx()` / `__serial_lpc32xx_tx()`, IRQ handler `serial_lpc32xx_interrupt()`, termios path `serial_lpc32xx_set_termios()`.
- Dependencies/configuration: Platform/DT compatible `"nxp,lpc3220-hsuart"`, external helper `lpc32xx_loopback_set()`, serial core, and console support under `CONFIG_SERIAL_HS_LPC32XX_CONSOLE`.
- Integration role: Probe assigns global slot from `uarts_registered`, sets loopback mode by default, and registers each MMIO port. Startup flushes FIFOs, resets latched interrupts, programs control/rate registers, then requests IRQ and enables RX/error interrupts.
- Risks: Port indexing depends on probe order through global `uarts_registered`, not DT aliasing. `serial_hs_lpc32xx_probe()` increments `uarts_registered` before `uart_add_one_port()` succeeds and does not roll back on failure. `serial_lpc32xx_set_termios()` forces 8N1 and masks out multiple termios features by design.
- Study notes: The hardware divisor search in `__serial_get_clock_div()` is a local approximation loop around a base divider; useful if tracing exact baud error behavior.
