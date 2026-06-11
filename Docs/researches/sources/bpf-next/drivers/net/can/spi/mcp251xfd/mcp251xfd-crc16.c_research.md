# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-crc16.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-crc16.c`
- Purpose: local CRC16 implementation for MCP251xFD SPI CRC framing because the generic kernel CRC16 does not match the controller’s bit ordering.
- Important symbols/config: lookup table `mcp251xfd_crc16_table`; byte step `mcp251xfd_crc16_byte()`; exported helpers `mcp251xfd_crc16_compute()` and `mcp251xfd_crc16_compute2()`.
- Dependencies/integration: consumed by CRC regmap paths and TX/register command builders to append or verify SPI transaction CRCs.
- Risks/study notes: algorithm choice is controller-specific; any table or byte-order change would break all CRC-protected register/RAM accesses.
