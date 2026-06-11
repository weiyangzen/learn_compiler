# Research: sources/bpf-next/drivers/tty/serial/serial_base.h

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/serial_base.h`
- Purpose: internal header for the newer serial-core “base bus” layer that models controller and port devices separately from physical UART drivers.
- Important symbols/configuration: `struct serial_ctrl_device` and `struct serial_port_device`; helper casts; declarations for base-bus init/exit, device add/remove, and the registration path split between `serial_ctrl_*`, `serial_core_*`, and base-driver registration.
- Dependencies: core device model, IDA, `uart_port`, `uart_driver`.
- Integration role: shared contract between `serial_base_bus.c`, `serial_ctrl.c`, `serial_port.c`, and `serial_core.c`.
- Risks: it is an internal API, not a stable external header; the distinction between “ctrl”, “port”, and serial core helpers matters for lifecycle and PM.
- Study notes: read alongside `serial_base_bus.c` and `serial_port.c` to see how `uart_add_one_port()` now creates extra device objects.
