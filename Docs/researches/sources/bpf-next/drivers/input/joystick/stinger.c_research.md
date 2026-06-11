# Research: sources/bpf-next/drivers/input/joystick/stinger.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/stinger.c`
- Purpose: serio/input driver for the Gravis Stinger gamepad.
- Important symbols: `stinger_interrupt()` buffers fixed 4-byte packets; `stinger_process_packet()` maps bytes into 10 buttons and 2 axes.
- Configuration/protocol: packets are always 4 bytes; axis sign bits live in `data[0]` while magnitude is split across `data[1]`/`data[2]`; button bits are spread across `data[0]` and `data[3]`.
- Dependencies/integration: simple `serio_driver`; one `input_dev` with `EV_KEY` and `EV_ABS`.
- Risks: no explicit resynchronization strategy beyond consuming every 4 bytes, so a lost serial byte shifts decoding until the stream naturally realigns.
- Study notes: good small example of old input drivers that do direct bitfield-to-event translation with almost no abstraction.
