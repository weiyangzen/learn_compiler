# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_packets.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_packets.h`
- Purpose: wire-format definitions for Goya command packets sent to hardware.
- Important symbols: `enum packet_id`, packet header ID shift/mask, common control-field masks (`EB`, `RB`, `MB`, opcode), and per-packet structs such as `packet_wreg32`, `packet_lin_dma`, `packet_cp_dma`.
- Dependencies/integration: depends on `<linux/types.h>` and little-endian integer types; forms the ABI between kernel packet validation/building code and firmware/hardware command processors.
- Risks/study notes: structs rely on exact layout and endianness; comments note kernel validates only the 8-byte header generically, so packet-specific consumers must match `packet_id` precisely.
