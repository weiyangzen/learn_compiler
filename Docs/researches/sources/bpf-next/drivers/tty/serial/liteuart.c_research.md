# Research: sources/bpf-next/drivers/tty/serial/liteuart.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/liteuart.c`
- Purpose: LiteX LiteUART serial driver supporting either interrupt-driven I/O or timer-based polling fallback, plus console/earlycon.
- Important symbols: `struct liteuart_port`, CSR offsets `OFF_*`, event bits `EV_TX`/`EV_RX`, `liteuart_interrupt()`, `liteuart_timer()`, `liteuart_probe()`, xarray `liteuart_array`.
- Dependencies/configuration: Uses LiteX CSR helpers `litex_read8()`/`litex_write8()`, serial core, DT compatible `"litex,liteuart"`, and optional console under `CONFIG_SERIAL_LITEUART_CONSOLE`. Port numbering is allocated from an `xarray`.
- Integration role: Probe maps registers, optionally grabs IRQ, allocates line number via alias or free slot, and registers a `uart_port`. Startup requests IRQ when possible; otherwise it arms a polling timer that reuses the interrupt handler path.
- Risks: `liteuart_timer()` calls `liteuart_interrupt(0, port)` but the IRQ handler expects `struct liteuart_port *`; that looks type-inconsistent and likely wrong. `liteuart_shutdown()` frees IRQ with `free_irq(port->irq, port)` although request used `uart` as `dev_id`. `liteuart_tx_empty()` only checks “not full”, not true empty.
- Study notes: The driver is minimal because hardware lacks modem control and baud programming registers; `set_termios()` only updates timeout/baud bookkeeping in the serial core.
