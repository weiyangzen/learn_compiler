# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.h

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.h`
- Purpose: declares the generic RAM-layout model used to size CAN controller RX/TX FIFOs and coalescing regions.
- Important symbols/config: `enum can_ram_mode`, `struct can_ram_obj_config`, `struct can_ram_config`, `struct can_ram_layout`, and `can_ram_get_layout()`.
- Dependencies/integration: shared between MCP251xFD ring code and ethtool code; depends only on ethtool request structs and simple scalar constraints.
- Risks/study notes: this header defines an internal sizing contract rather than hardware register layout, but its fields directly shape ring sizes and therefore memory map calculations.
