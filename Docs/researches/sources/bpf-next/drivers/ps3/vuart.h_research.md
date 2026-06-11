# Research: sources/bpf-next/drivers/ps3/vuart.h

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ps3/vuart.h`
Purpose: shared interface for PS3 virtual UART ports and drivers.

Important symbols/configuration: `struct ps3_vuart_port_driver` extends `ps3_system_bus_driver` with `probe/remove/shutdown/work`; `struct ps3_vuart_stats`, `struct ps3_vuart_work`, and trigger/interrupt APIs describe runtime support.

Dependencies: rooted in `asm/ps3.h` system-bus types and workqueue infrastructure.

Integration role: consumers like `ps3av.c` register a vuart-port driver and use the read/write/interrupt helpers declared here to exchange firmware packets.

Risks: header exposes low-level async RX/TX controls without documenting ordering/lifetime rules; callers must understand system-bus ownership and work conversion helpers themselves.

Study notes: useful as the transport contract for all `drivers/ps3` vuart-based code. `ps3_system_bus_dev_to_vuart_drv()` and `ps3_vuart_work_to_system_bus_dev()` are the main type adapters.
