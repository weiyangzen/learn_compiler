# Research: sources/bpf-next/drivers/input/joystick/spaceorb.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/spaceorb.c`
- Purpose: serio/input driver for SpaceTec SpaceOrb 360 and Avenger 6DOF controllers.
- Important symbols: `spaceorb_interrupt()` performs packet resync on the high bit, `spaceorb_process_packet()` validates checksum and decodes reset/data/error packets.
- Configuration/protocol: packets are XOR-checksummed; `'D'` packets contain obfuscated axis bytes XORed with `"SpaceWare"` before unpacking six 10-bit signed values; `'K'` is button-only, `'R'` is reset/info, `'E'` is device error.
- Dependencies/integration: integrates through `serio` and registers one input device with 6 axes and 6 buttons.
- Risks: bit-packing is dense and hard to audit; if byte alignment is lost, parsing waits for the next high-bit packet start; checksum failure just drops the packet without diagnostics.
- Study notes: the axis unpacking math in `spaceorb_process_packet()` is the main protocol knowledge; the button and axis tables near the top define the user-visible mapping.
