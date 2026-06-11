# Research: sources/bpf-next/drivers/tty/serial/apbuart.c

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/apbuart.c`
- Purpose: GRLIB APBUART serial driver using `serial_core`, with optional console on `ttyS`, DT-based static discovery, and simple IRQ-driven RX/TX.
- Important symbols/config: register access and status/control bits come from `apbuart.h`; `grlib_apbuart_ports[]` and `grlib_apbuart_nodes[]` are prefilled by `grlib_apbuart_configure()` before platform probing; `grlib_apbuart_ops` is the uart-ops table.
- Dependencies: Open Firmware node scanning (`for_each_matching_node`), platform driver binding, serial core, TTY flip buffer; hardware-specific flow control is treated as always handled in silicon.
- Integration role: init scans matching DT nodes, ioremaps each MMIO region, infers FIFO size with `apbuart_scan_fifo_size()`, registers the uart driver, then platform probe matches device nodes back to the prebuilt port table and calls `uart_add_one_port()`.
- Risks: old DT parsing conventions (`freq`, `ampopts`, custom `amba_prom_registers`) and manual `ioremap()`/global arrays make this driver less self-contained than newer devm-based drivers; `apbuart_request_port()` has unreachable trailing code; no break transmit support and modem control is effectively stubbed; FIFO-size probing temporarily manipulates TX state and assumes exclusive hardware access.
- Study notes: the design is unusual because resource discovery happens globally in `grlib_apbuart_configure()` rather than per-device in probe.
