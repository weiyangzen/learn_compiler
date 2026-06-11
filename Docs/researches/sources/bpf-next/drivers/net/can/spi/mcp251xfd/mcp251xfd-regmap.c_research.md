# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-regmap.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-regmap.c`
- Purpose: custom regmap bus backend for MCP251xFD SPI accesses, supporting both plain and CRC-protected protocols plus partial-register update logic.
- Important symbols/config: nocrc/crc gather write/read/update functions; `mcp251xfd_update_bits_read_reg()` status table; register access table `mcp251xfd_reg_table`; bus/config pairs `mcp251xfd_bus_nocrc` and `mcp251xfd_bus_crc`; public `mcp251xfd_regmap_init()`.
- Dependencies/integration: uses CRC helpers, SPI command builders from `mcp251xfd.h`, per-device quirk flags, and shared DMA-safe transfer buffers stored in `mcp251xfd_priv`.
- Risks/study notes: contains silicon errata workaround that splits IOCON writes to avoid clearing `LAT0/LAT1`; CRC read path has special-case recovery for `TBC` and first `OSC` reads; `map_reg` and `map_rx` can point to different regmaps depending on quirks, so caller assumptions about access mode matter.
