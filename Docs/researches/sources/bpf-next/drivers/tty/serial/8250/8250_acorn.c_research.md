# Research: sources/bpf-next/drivers/tty/serial/8250/8250_acorn.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_acorn.c`
- **Purpose:** Registers Acorn expansion-card serial hardware as one or more 8250 ports.
- **Important symbols/config:** `struct serial_card_type`, `struct serial_card_info`, `serial_card_probe()/remove()`, card descriptors `atomwide_type` and `serport_type`, `serial_cids[]`.
- **Dependencies:** Acorn ecard subsystem, `serial8250_register_8250_port()`, memory-mapped UART access with `regshift = 2`.
- **Integration role:** Detects supported expansion cards, maps the card resource, then registers each port with the 8250 core using the card-specific offset/uartclk metadata.
- **Risks:** Multiport registration is best-effort; individual `serial8250_register_8250_port()` failures are stored per port but not deeply handled. Removal depends on valid `info->ports[]` bookkeeping.
- **Study notes:** Good example of translating board/card metadata into repeated 8250 registrations.
