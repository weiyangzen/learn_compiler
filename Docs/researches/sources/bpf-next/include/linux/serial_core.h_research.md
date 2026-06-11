# Research: sources/bpf-next/include/linux/serial_core.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/serial_core.h`
- Purpose: primary serial/UART core contract between tty/console infrastructure and low-level UART drivers; defines driver vtable, per-port state, console/earlycon helpers, tx/rx helpers, PM states, and registration APIs.
- Important symbols: `struct uart_ops` is the required low-level callback surface; `struct uart_port` is the central per-port object with MMIO/PIO accessors, modem control, RS485/ISO7816 state, locks, flags/status, and console attachment; `struct uart_driver` and `struct uart_state` bind ports to tty core.
- Configuration/dependencies: behavior changes under `CONFIG_SERIAL_CORE_CONSOLE`, `CONFIG_CONSOLE_POLL`, `CONFIG_SERIAL_EARLYCON`, and `CONFIG_MAGIC_SYSRQ_SERIAL`; relies on tty, console, spinlock, sysrq, and UAPI serial flag definitions.
- Integration role: low-level drivers populate `uart_ops`/`uart_port`, register via `uart_register_driver()` and `uart_add_one_port()`, use helpers like `uart_port_tx*()`, `uart_handle_cts_change()`, `uart_insert_char()`, and earlycon declaration macros.
- Risks: heavy lock/IRQ discipline is encoded in comments and wrappers; direct mutation of `up->cons`, `flags`, or `status` outside documented locking rules is unsafe; macro-based tx helpers assume `port->state`/FIFO are valid and can stop TX automatically unless `UART_TX_NOSTOP` is used.
- Study notes: the nbcon-aware lock wrappers are a notable detail; they extend the raw spinlock with console device acquisition, so any driver bypassing `uart_port_lock*()` may miss console synchronization.
