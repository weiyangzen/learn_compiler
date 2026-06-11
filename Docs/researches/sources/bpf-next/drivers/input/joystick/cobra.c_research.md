# Research: sources/bpf-next/drivers/input/joystick/cobra.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/cobra.c`
- Purpose: Creative Labs Blaster GamePad Cobra driver using gameport packet capture for up to two pads on one port.
- Important symbols/config: `cobra_read_packet()` reads 36-bit frames and rotates them until a sync pattern matches; `cobra_btn[]` defines button ordering; `exists` bitmask tracks which subdevices are present.
- Dependencies/integration: raw `gameport` polling with input device registration per detected pad. Reports digital axes `ABS_X/ABS_Y` and a fixed button set.
- Risks/study notes: heavy dependence on exact framing and strobe timing; code explicitly rejects devices with the “Ext bit” set and only logs an ID warning; partial failure handling unregisters already-created child devices.
