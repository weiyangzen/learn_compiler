# Research: sources/bpf-next/drivers/net/can/spi/Makefile

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/spi/Makefile`
- Build manifest for SPI CAN drivers: `hi311x.o`, `mcp251x.o`, and always-descended `mcp251xfd/` subdirectory.
- Risks/study notes: `mcp251xfd/` inclusion is unconditional at make level, but object emission remains config-gated inside that subtree.
