# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-chip-fifo.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-chip-fifo.c`
- FIFO/filter initialization logic for MCP251xFD chips: programs TEF, TX FIFO, RX FIFOs, and RX filter-to-FIFO bindings using regmap writes and ring metadata (`fifo_nr`, `obj_num`, payload size).
- Risks/study notes: RX overflow interrupts are deliberately enabled on every RX FIFO to catch MAB overflow conditions; payload size is switched between 8-byte classic CAN and 64-byte FD mode; one-shot vs unlimited retransmit maps directly from `CAN_CTRLMODE_ONE_SHOT` into hardware `TXAT` policy.
