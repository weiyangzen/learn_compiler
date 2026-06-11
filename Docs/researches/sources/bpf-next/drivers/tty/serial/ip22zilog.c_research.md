# Research: sources/bpf-next/drivers/tty/serial/ip22zilog.c

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/ip22zilog.c`
- Purpose: serial-core driver for SGI IP22 Zilog 8530 channels, including tty handling and optional console support.
- Important symbols/config: `struct uart_ip22zilog_port`, register shadow array `curregs[NUM_ZSREGS]`, channel flags like `IP22ZILOG_FLAG_TX_ACTIVE`/`_REGS_HELD`, register load path `__load_zsregs()`, receive/transmit/status handlers, and hardware settle-delay macros `ZSDELAY()`/`ZSDELAY_LONG()`.
- Dependencies: platform bus, serial-core, tty flip buffer, sysrq/console, SGI/IP22 platform headers, and the register definitions/layout in `ip22zilog.h`. Correctness depends on software delays after MMIO accesses.
- Integration role: `ip22zilog_probe()` maps the shared Zilog layout, prepares two `uart_port`s (channel A/B), installs a shared IRQ, and registers both ports. Runtime is interrupt-driven with manual per-register programming and deferred register reloads when TX is active.
- Risks: hardware access is timing-sensitive; many helpers require `port.lock` plus IRQs disabled. `ip22zilog_status_handle()` compares modem bits with `((status ^ prev_status) ^ DCD/CTS)`, which is non-obvious and worth rechecking. Removal does not free the IRQ requested in probe, suggesting lifecycle asymmetry. Console special-casing also means startup/shutdown paths differ materially from normal tty open/close.
- Study notes: the core pattern is “shadow registers in software, push to hardware when safe”. Study `ip22zilog_convert_to_zs()` plus `__load_zsregs()` to understand how termios maps onto Z8530 register programming.
