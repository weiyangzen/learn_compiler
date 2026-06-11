# Research: sources/bpf-next/drivers/tty/serial/8250/8250_platform.c

Source group: `group-003378-3206b8309c59`
Grouped report: `Docs/researches/groups/group-003378-3206b8309c59_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_platform.c`
Purpose: universal platform/legacy 8250 driver covering ISA-defined ports, platform-provided `plat_serial8250_port` arrays, and ACPI-enumerated generic 16550A devices.

Important symbols/configuration: module parameters `share_irqs` and `nr_uarts` shape runtime behavior. `serial8250_isa_init_ports()` bootstraps static ISA ports from `SERIAL_PORT_DFNS`; `serial8250_set_isa_configurator()` lets platform code inject an ISA configurator callback. `serial8250_probe_acpi()` converts a single ACPI memory/IO resource into a registered 16550A port with default clock `1843200`. `serial8250_probe_platform()` clones a caller-supplied `plat_serial8250_port` array into temporary `uart_8250_port` objects and registers each.

Dependencies/integration: sits above the 8250 core driver state (`serial8250_reg`, `serial8250_get_port`, `serial8250_register_ports`) and below platform/ACPI enumeration. Module init registers the UART driver, PnP layer, a legacy `serial8250` platform device, then the platform driver itself.

Risks: removal/suspend/resume iterate globally over `UART_NR` or `nr_uarts` and identify matching ports by `up->port.dev == &dev->dev`; correctness depends on device pointers being stable and unique. ACPI probing currently assumes one resource and defaults many properties, so odd firmware descriptions may need extra property parsing elsewhere. IRQ sharing remains user-configurable and is explicitly unsafe on edge-triggered interrupts.

Study notes: the file is mostly orchestration. The meaningful split is ISA bootstrap, platform-data probe path, and ACPI probe path.
