# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.c`
- Purpose: computes legal RX/TX object counts and coalescing partitions within fixed controller RAM and FIFO-depth constraints.
- Important symbols/config: `can_ram_clamp()`, `can_ram_rounddown_pow_of_two()`, and exported `can_ram_get_layout()`.
- Dependencies/integration: generic helper for MCP251xFD ethtool setup and ring allocation; parameterized by `struct can_ram_config` from `mcp251xfd-ram.h`.
- Risks/study notes: the logic intentionally rounds FIFO populations to powers of two and reserves part of FIFO 0 for coalescing; invalid user requests silently degrade to legal layouts rather than failing.
