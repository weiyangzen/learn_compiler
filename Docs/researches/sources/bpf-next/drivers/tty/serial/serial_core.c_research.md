# Research: sources/bpf-next/drivers/tty/serial/serial_core.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/serial_core.c`
- Purpose: main Linux serial core TTY/UART glue: driver registration, open/close, TX buffering, termios, modem handling, RS485/ISO7816 ioctls, suspend/resume helpers, tty device attributes, console helpers, and port registration orchestration.
- Important symbols/configuration: `struct uart_state` management via `drv->state`; `uart_ops`-backed tty operations in `uart_ops`; `uart_register_driver()/uart_unregister_driver()`; `serial_core_register_port()/serial_core_unregister_port()` path; RS485 sanitization helpers; console parsing/setup helpers.
- Key mechanics: serial core allocates per-line state and xmit FIFO page, mediates locking via `port->mutex` and `port->lock`, and calls hardware-driver ops only through `uart_port` references. Port registration now also creates serial-base controller/port devices before TTY registration.
- Dependencies: tty core, console core, GPIO descriptors, PM runtime, OF/properties, security hooks, serial-base internal API.
- Integration role: all hardware drivers in this subset plug into this file via `uart_driver` + `uart_port` + `uart_ops`. It is the behavioral center for line discipline, ioctls, modem status, and userspace ABI.
- Risks: lifecycle is intricate, with separate port mutex, port spinlock, refcounted `uart_port_ref()`, tty-port state, PM state, and synthetic devices; bugs here affect every UART driver. RS485 config sanitization is centralized, so driver-specific assumptions must align with core policy. Some paths intentionally accept degraded behavior for admin tools (`setserial`) even after startup failures.
- Study notes: start with `uart_register_driver()`, `uart_add_one_port()` (implemented elsewhere), `serial_core_add_one_port()`, then open/startup and write/start_tx paths. The RS485 and suspend/resume sections are especially relevant for modern drivers.
