# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-dump.h

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-dump.h`
- Purpose: shared on-wire/in-memory format definitions for MCP251xFD devcoredump objects.
- Important symbols/config: `MCP251XFD_DUMP_MAGIC`; object type enum (`REG`, `TEF`, `RX`, `TX`, `END`); ring key enum; packed header/value structs `mcp251xfd_dump_object_header` and `mcp251xfd_dump_object_reg`.
- Dependencies/integration: consumed by dump producer code; any userspace decoder must match these enums and little-endian fields.
- Risks/study notes: negative enum value for `END` becomes a 32-bit encoded type in the dump stream; changing enum ordering would break dump readers.
