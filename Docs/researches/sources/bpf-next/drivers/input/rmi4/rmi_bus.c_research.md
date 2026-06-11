# Research: sources/bpf-next/drivers/input/rmi4/rmi_bus.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_bus.c`
- Purpose: core RMI4 bus implementation that registers physical transport devices, instantiates per-function devices, matches them to handlers, creates nested IRQ mappings, and bootstraps function-handler registration.
- Important symbols/config: transport/device registration via `rmi_register_transport_device()`, function registration via `rmi_register_function()`, handler registration via `__rmi_register_function_handler()`, `rmi_bus_type`, `rmi_create_function_irq()`, and `rmi_of_property_read_u32()`.
- Dependencies/integration/risk: depends on generic driver core, irqdomain, OF, and exported handler objects from `rmi_driver.h`; integrates as the bus substrate beneath transport drivers and function handlers; risk areas are dynamic IRQ mapping/lifetime, automatic handler table composition based on `CONFIG_RMI4_*`, and requiring function numbers to match handlers exactly.
