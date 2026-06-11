# Research: sources/bpf-next/drivers/tty/serial/8250/8250_early.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_early.c`
- **Purpose:** Early console support for 8250/16550-compatible UARTs before the full serial driver stack is initialized.
- **Important symbols/config:** `serial8250_early_in/out()`, `early_serial8250_setup()`, `early_serial8250_write()`, optional polling read path, multiple `EARLYCON_DECLARE` / `OF_EARLYCON_DECLARE` entries, `early_serial8250_rs2_setup()`.
- **Dependencies:** Earlycon/console framework, raw MMIO/IO-port access, basic UART register definitions, optional `CONFIG_CONSOLE_POLL`.
- **Integration role:** Lets boot arguments like `earlycon=uart8250,...` or matching DT compatibles provide console output/input before normal tty registration.
- **Risks:** Minimal initialization only; if `device->baud` is absent it assumes firmware already configured the UART and merely masks interrupts. Access paths depend on correct `iotype`/`regshift`.
- **Study notes:** This file is deliberately self-contained and avoids the full 8250 core; it exists to get bytes in/out as early as possible.
