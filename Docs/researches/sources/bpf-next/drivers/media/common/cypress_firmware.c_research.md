# Research: sources/bpf-next/drivers/media/common/cypress_firmware.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/cypress_firmware.c`
- Purpose: downloads firmware images into Cypress AN2135/AN2235/FX2 USB controllers by writing firmware records directly into device memory and toggling CPU reset.
- Important symbols: `usb_cypress_writemem()` wraps vendor request `0xa0`; `cypress_get_hexline()` parses one firmware record into `struct hexline`; `cypress_load_firmware()` stops CPU, writes all records, then restarts CPU.
- Dependencies: Linux USB control messaging, firmware loader API, and controller metadata from the local `cypress[]` table (`cs_reg` differs between FX1/FX2 families).
- Integration role: generic helper for DVB USB-style devices that ship with RAM-loaded Cypress controllers.
- Risks: parser assumes a packed binary representation of Intel-HEX-like lines rather than text; checksum is parsed but never validated; `type` indexes directly into `cypress[]` without local bounds checking; partial USB transfers are treated as hard errors.
- Study notes: the essential hardware contract is “write `1` to CPU CS register, stream records, write `0` back”; extended linear-address records are partially supported by folding high address bytes into `hx->addr`.
