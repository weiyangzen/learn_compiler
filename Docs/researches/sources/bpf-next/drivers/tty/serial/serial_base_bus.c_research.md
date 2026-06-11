# Research: sources/bpf-next/drivers/tty/serial/serial_base_bus.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/serial_base_bus.c`
- Purpose: implements the `serial-base` bus and the synthetic controller/port device objects used by serial core.
- Important symbols/configuration: `serial_ctrl_type`, `serial_port_type`, `serial_base_bus_type`, `serial_base_device_init()`, and add/remove helpers for controller and port devices. `serial_base_match_and_update_preferred_console()` supports console naming via `DEVNAME:ctrl.port`.
- Dependencies: generic driver core, fwnode/property helpers, IDA, module/bus infrastructure.
- Integration role: creates a bus namespace where controller and port devices can have their own drivers (`serial_ctrl.c`, `serial_port.c`) and PM policies, while reusing the parent UART device’s fwnode.
- Risks: initialization is deferred until `arch_initcall`; early callers get `-EPROBE_DEFER`. Device naming depends on `ctrl_id`/`port_id` correctness. Port-device ID allocation is local to each controller device.
- Study notes: the lifecycle is synthetic-device-oriented rather than UART-data-path-oriented; understanding this file clarifies why `uart_add_one_port()` now does more than tty registration.
