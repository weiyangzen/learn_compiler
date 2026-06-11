# Research: sources/bpf-next/drivers/input/joystick/guillemot.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/guillemot.c`
- Purpose: gameport driver for Guillemot digital pads using a 17-byte framed packet.
- Important symbols/config: `guillemot_type[]` currently exposes one known type (`0x00`, “Guillemot Pad”); `guillemot_read_packet()` captures bits into bytes; `guillemot_poll()` validates `0x55 ... 0xaa` framing and reports axes/buttons/hat.
- Dependencies/integration: raw gameport polling with one input device per port and static capability description from the detected type table.
- Risks/study notes: visible support is narrow because only one type table entry exists; disconnect log prints `"Failed %d reads out of %d"` with `reads`/`bads` order that looks suspicious; protocol rejection is strict on packet size and sentinels.
