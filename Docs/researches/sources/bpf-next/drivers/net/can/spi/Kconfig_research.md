# Research: sources/bpf-next/drivers/net/can/spi/Kconfig

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/spi/Kconfig`
- Top-level Kconfig menu for SPI-attached CAN controllers, enabling `HI311X`, `MCP251X`, and the nested `mcp251xfd` family.
- Risks/study notes: only dependency expressed here is `SPI`; controller-specific runtime needs (clock/regulators/GPIO) are left to each driver.
