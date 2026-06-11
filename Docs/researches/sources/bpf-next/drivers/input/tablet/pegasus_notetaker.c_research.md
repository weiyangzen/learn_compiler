# Research: sources/bpf-next/drivers/input/tablet/pegasus_notetaker.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/pegasus_notetaker.c`
- Purpose: USB tablet driver for Pegasus Mobile Notetaker pen devices that require vendor control messages to enter XY mode.
- Important symbols/config: `pegasus_control_msg()` wraps HID `SET_REPORT`; `pegasus_set_mode()` sends `{0x80,0xb5,led,mode}`; `pegasus_parse_packet()` handles special button packets and normal XY pen packets; work item `init` re-sends init mode when the device button is pressed.
- Dependencies/integration: USB interrupt URB plus autosuspend support; uses `pm_mutex` and `is_open` to serialize open/suspend/resume/reset_resume flows.
- Risks/study notes: device button events schedule reinitialization asynchronously; “pen-up” is inferred from `x == 0 && y == 0`; probe only accepts interface 0 and requires endpoint packet size at least `NOTETAKER_PACKET_SIZE`.
