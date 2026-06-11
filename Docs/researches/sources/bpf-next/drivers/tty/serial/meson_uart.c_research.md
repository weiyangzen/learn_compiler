# Research: sources/bpf-next/drivers/tty/serial/meson_uart.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/meson_uart.c`
- Purpose: Amlogic Meson UART driver with DT-based probing, optional CTS/RTS support, dual tty driver naming (`ttyAML` vs `ttyS`), console support, earlycon, and poll hooks for kgdb/console polling.
- Important symbols: register bits `AML_UART_*`, global `meson_ports[]`, `meson_uart_ops`, `meson_uart_change_speed()`, `meson_receive_chars()`, probe helpers `meson_uart_probe_clocks()` / `meson_uart_probe()`.
- Dependencies/configuration: Platform/DT driver with several compatible strings and per-SoC quirks in `struct meson_uart_data` (`has_xtal_div2`, alternate uart driver choice). Console support under `CONFIG_SERIAL_MESON_CONSOLE`; poll hooks under `CONFIG_CONSOLE_POLL`.
- Integration role: Probe gets alias-based port ID, clocks, FIFO size, optional RTS/CTS flag, resets hardware before registration, then adds the port to the ընտry-specific `uart_driver`. Removal unregisters the shared driver when the last port disappears.
- Risks: Two separate `uart_driver` instances are selected by match data, so naming/driver lifetime depends on SoC. RX error accounting increments `frame` for parity errors in `meson_receive_chars()`. Removal scans `meson_ports[]` before unregistering the driver, which assumes one driver type remains globally coherent.
- Study notes: Baud programming has a notable split: if `uartclk == 24MHz`, it uses XTAL mode and optionally `/2`; otherwise it uses a `/4` reference path. `meson_uart_reset()` is intentionally called before `port->lock` exists.
