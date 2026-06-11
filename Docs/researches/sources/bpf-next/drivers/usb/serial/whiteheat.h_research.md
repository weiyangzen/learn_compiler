# Research: sources/bpf-next/drivers/usb/serial/whiteheat.h

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/serial/whiteheat.h`
- Purpose: firmware/protocol ABI for WhiteHEAT command messages and replies.
- Important symbols: command opcodes `WHITEHEAT_OPEN`..`WHITEHEAT_CMD_FAILURE`, flow/parity constants, and packed `struct whiteheat_port_settings`, which encodes port number, little-endian baud, framing, software/hardware flow control, and loopback.
- Integration role: `whiteheat.c` builds these structs and sends them verbatim over the command endpoint; correctness of field order and packing matters for device firmware compatibility.
- Dependencies: Linux integer types (`__u8`, `__le32`, `__u16`) and consumer code in `whiteheat.c`.
- Risks: ABI is firmware-facing, so any layout change would break protocol; only `whiteheat_port_settings` is explicitly packed, so consumers must use the other structs exactly as defined by current compiler/kernel ABI expectations.
- Study notes: the file also documents device semantics the C file relies on, such as `WHITEHEAT_GET_DTR_RTS` returning `mcr`, status/event bit meanings, EEPROM layout in `whiteheat_hw_info`, and NAND-like “dump/test” command families that this driver mostly does not use.
