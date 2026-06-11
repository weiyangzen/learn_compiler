# Research: sources/bpf-next/include/linux/rmi.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rmi.h`
Purpose: core public definitions for Synaptics RMI4 input devices, their transport abstraction, driver hooks, and platform data overrides. Important symbols: sensor/gpio/power/SPI platform-data structs, `struct rmi_function_descriptor`, `struct rmi_transport_dev`, `struct rmi_transport_ops`, `struct rmi_driver`, `struct rmi_device`, and `struct rmi_driver_data`.
Dependencies/integration: bridges bus transports (`i2c`/`spi`-style via `struct device`) to input subsystem objects and IRQ handling, with per-function metadata discovered from the RMI page description table. Risks/study notes: platform data can override firmware-reported behavior substantially; `rmi_driver_data` packs IRQ bookkeeping and FIFO state, so lifetime and synchronization around attention data are central.
