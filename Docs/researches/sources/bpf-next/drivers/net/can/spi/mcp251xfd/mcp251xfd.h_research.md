# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd.h

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd.h`
- Purpose: central private header defining controller registers, SPI command formats, quirks, ring/transfer structs, helper macros, and cross-file prototypes.
- Important symbols/config: full register map and bit definitions; quirk flags (`CRC_*`, `ECC`, `HALF_DUPLEX`, `MAB_NO_WARN`); packed wire structs (`mcp251xfd_buf_cmd*`, `mcp251xfd_map_buf_*`, TX/RX/TEF objects); `struct mcp251xfd_priv`; address/ring/timestamp helper inlines.
- Dependencies/integration: shared by the whole MCP251xFD driver family; many helpers encode ABI-like SPI frame layout and RAM object placement used directly on the wire.
- Risks/study notes: structure packing/endian annotations are critical for SPI correctness; ring helper math assumes power-of-two object counts; register and RAM address helpers form the basis for every transfer builder.
