# Research: sources/bpf-next/drivers/net/can/spi/mcp251x.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251x.c`
- SPI CAN driver for Microchip MCP2510/2515/25625: provides low-level SPI/register helpers, optional GPIO exposure for RXnBF/TXnRTS pins, frame pack/unpack, normal/sleep/wake transitions, TX workqueue and restart workqueue, threaded IRQ processing, suspend/resume, and CAN netdev registration.
- Risks/study notes: 2510 has several special-case paths (slower SPI default, explicit RX/TX register access/clears); RX overflow and bus-state handling are interrupt-driven via `CANINTF`/`EFLG`; open error unwinding is carefully structured to avoid deadlock with a possibly-blocked threaded IRQ; only classic CAN is supported here.
