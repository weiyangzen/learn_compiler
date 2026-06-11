# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/Kconfig

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/Kconfig`
- Kconfig for the newer MCP251xFD FD-CAN family, selecting `CAN_RX_OFFLOAD`, `REGMAP`, `WANT_DEV_COREDUMP`, and `GPIOLIB`, with an optional sanity-check toggle.
- Risks/study notes: `CAN_MCP251XFD_SANITY` explicitly trades runtime overhead for extra internal consistency checks.
