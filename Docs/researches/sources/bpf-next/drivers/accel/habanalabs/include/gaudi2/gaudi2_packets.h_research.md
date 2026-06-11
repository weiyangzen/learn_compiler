# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_packets.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_packets.h`
- Purpose: hardware packet format definitions for Gaudi2 command submission and packet validation.
- Important symbols: packet ID encoding lives in bits `[60:56]` via `PACKET_HEADER_PACKET_ID_SHIFT/MASK`; `enum packet_id` defines supported opcodes from `PACKET_WREG_32` through `PACKET_WREG_64_LONG`.
- Common control fields: `GAUDI2_PKT_CTL_*` macros define opcode and barrier bits (`EB`, `RB`, `MB`) in the 32-bit `ctl` word.
- Packet layouts: `struct gaudi2_packet` is a generic header plus flexible payload; typed packet structs cover NOP/STOP, register writes, long/short/protected messages, fence, linear DMA, repeat/wait/arb point, CB list, load-and-execute, and CP DMA.
- Specialized field macros: short message fields split SOB/monitor behavior; fence fields encode decrement/target/id; linear DMA fields expose write-completion, endianness, memset, and context ID bits.
- Dependencies/integration: uses `<linux/types.h>` and little-endian types. Higher-level queue or CS code can parse the header, validate `packet_id`, then cast `contents` to the matching packet struct.
- Risks: these structs are wire format, so padding/alignment/endian mistakes are fatal; flexible-array packets need caller-side length validation; `MAX_PACKET_ID` is derived from the bit-width, not the highest currently defined opcode.
