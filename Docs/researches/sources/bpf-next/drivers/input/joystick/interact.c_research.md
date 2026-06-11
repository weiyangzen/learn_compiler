# Research: sources/bpf-next/drivers/input/joystick/interact.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/interact.c`
- Purpose: gameport driver for InterAct digital controllers such as HammerHead/FX and ProPad 8.
- Important symbols/config: `interact_type[]` table maps IDs to axis/button layouts and packet lengths; `interact_read_packet()` captures three serial bitstreams in parallel; `interact_poll()` decodes mode-specific axis/button fields.
- Dependencies/integration: raw gameport polling, one input device per port, fixed vendor ID `GAMEPORT_ID_VENDOR_INTERACT`.
- Risks/study notes: connect validates two high bytes from the 32-bit discovery packet before trusting `data[2] >> 16` as the type ID; packet decoding is layout-specific and left-shifts data to normalize shorter packets.
