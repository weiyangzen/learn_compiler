# Research: sources/bpf-next/drivers/tty/serial/8250/8250_pericom.c

Source group: `group-003378-3206b8309c59`
Grouped report: `Docs/researches/groups/group-003378-3206b8309c59_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_pericom.c`
Purpose: dedicated driver for Pericom PI7C9X795x and a large set of ACCES I/O rebrands that expose simple port-I/O UARTs but require custom baud divisor programming.

Important symbols/configuration: `struct pericom8250` tracks BAR mapping, number of registered ports, and line numbers. `pericom_do_set_divisor()` searches a scratch-register-based prescaler setting (`scr` from 16 down to 5) to approximate requested baud within 2%; it then writes DLAB divisor plus register `2` with `16 - scr`. `pericom8250_probe()` derives `nr` from device ID encoding, maps BAR0, and registers each port with a fixed `uartclk = 921600 * 16`; for 4-port variants it special-cases port 4 at offset `0x38`.

Dependencies/integration: directly uses `serial8250_register_8250_port()` and standard PCI managed resource helpers. Unlike the generic driver, it does not use `8250_pcilib` or the big quirk/board tables.

Risks: device-count derivation is vendor-ID specific and encoded from device bits, so new rebrands may not fit. The special offset rule for 4-port hardware is hard-coded. `port->iotype` is always `UPIO_PORT` even though BAR0 is also mapped with `pcim_iomap`; that mapping is stored but not actively used in the visible code except as retained device context.

Study notes: this is a compact example of when a separate mini-driver is simpler than extending `8250_pci.c`: small ID table, fixed layout, single custom divisor routine.
