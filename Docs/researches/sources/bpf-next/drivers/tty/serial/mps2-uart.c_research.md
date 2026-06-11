# Research: sources/bpf-next/drivers/tty/serial/mps2-uart.c

Source group: `group-003384-ab721d841f6d`
Grouped report: `Docs/researches/groups/group-003384-ab721d841f6d_research.md`

## `sources/bpf-next/drivers/tty/serial/mps2-uart.c`
Purpose: Minimal ARM MPS2 UART driver with optional combined-IRQ mode, console support, and earlycon registration.

Important symbols/configuration:
- Register map is simple: `DATA`, `STATE`, `CTRL`, `INT`, `BAUDDIV`.
- `struct mps2_uart_port` extends `uart_port` with clock handle plus separate RX/TX IRQs and `UART_PORT_COMBINED_IRQ`.
- TX uses `mps2_uart_tx_chars()` and a “slow-start” in `mps2_uart_start_tx()` to seed transmission before IRQ-driven refill.
- RX path is polling the `UARTn_STATE_RX_FULL` bit and pushing bytes to tty.
- `ports_idr` is used to assign/find tty line numbers and console instances; aliases are preferred, cyclic allocation is fallback.
- `CONFIG_SERIAL_MPS2_UART_CONSOLE` adds console and OF earlycon support.

Dependencies:
- Serial core, platform/OF APIs, common clock framework, IDR allocator.
- Device tree must provide one IRQ (combined) or three IRQs (rx, tx, overrun).

Integration role:
- Registers `ttyMPS*` ports via `uart_add_one_port()`.
- OF match is only `"arm,mps2-uart"`.
- `arch_initcall()` registers the driver early enough for platform serial usage.

Risks:
- No modem-control implementation beyond fixed always-asserted return values.
- `set_termios()` forces fixed framing (`8N1`, no flow control), so hardware capability exposure is intentionally narrow.
- TX empty is inferred from “not full”, which is enough for flow but not a true drain check.
- No visible remove path or clock disable on remove; lifecycle is probe/register-centric.

Study notes:
- This file is structurally straightforward: startup IRQ registration, RX/TX handlers, and a very small termios model.
- Combined-IRQ handling is implemented by dispatching RX, then TX, then overrun handlers in sequence.
- Early console path reuses `uart_console_write()` with direct register polling and no extra hardware setup.
