# Research: sources/bpf-next/drivers/tty/serial/serial_port.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/serial_port.c`
- Purpose: driver and helpers for serial-base port devices, including runtime-PM behavior and firmware-property parsing for generic UART ports.
- Important symbols/configuration: `serial_port_runtime_suspend/resume()`, `serial_base_port_startup/shutdown()`, exported `uart_add_one_port()/uart_remove_one_port()` wrappers, and `uart_read_port_properties()` / `uart_read_and_validate_port_properties()`.
- Key mechanics: runtime PM only considers pending TX; suspend returns `-EBUSY` if the xmit FIFO is non-empty and retriggers TX. Property parsing reads `clock-frequency`, `reg-shift`, `reg-io-width`, `reg-offset`, FIFO size, no-loopback flag, serial alias, and IRQ information from firmware/platform resources.
- Dependencies: serial-base bus, serial core, PM runtime, OF/platform/PNP/property helpers.
- Integration role: this file is where a serial-base port device gets bound and where the long-standing `uart_add_one_port()` API now enters the new controller/port device stack.
- Risks: runtime PM logic explicitly ignores RX activity; property parsing mutates `mapbase/mapsize` and may validate or default them depending on which exported helper is used, so callers must initialize fields carefully.
- Study notes: if you are tracing modern serial port registration in this tree, `uart_add_one_port()` now lands here first, not directly in older serial-core code paths.
