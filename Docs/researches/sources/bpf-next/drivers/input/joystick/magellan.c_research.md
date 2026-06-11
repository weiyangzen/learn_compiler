# Research: sources/bpf-next/drivers/input/joystick/magellan.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/magellan.c`
- Purpose: serio driver for LogiCad3D Magellan / SpaceMouse 6DOF controllers using ASCII-like nibble-encoded packets.
- Important symbols/config: `magellan_crunch_nibbles()` validates upper-nibble encoding before stripping it; `magellan_process_packet()` handles `'d'` axis packets and `'k'` button packets terminated by `'\r'`.
- Dependencies/integration: attaches to `SERIO_RS232` with `SERIO_MAGELLAN`, registers one input device exposing 6 absolute axes and 9 buttons.
- Risks/study notes: parser trusts carriage-return framing and silently drops malformed-length packets; axis range is hardcoded to `-360..360` although raw values are reconstructed from 16-bit fields minus `32768`.
