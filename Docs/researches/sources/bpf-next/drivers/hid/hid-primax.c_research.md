# Research: sources/bpf-next/drivers/hid/hid-primax.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-primax.c`
- Purpose: fixes keyboards that encode modifier keys in-band among ordinary scancodes instead of in the HID modifier byte.
- Important symbols/config: `px_raw_event()` scans report ID 0 keyboard packets, moves usages `0xE0..0xE7` into `data[0]` modifier bits, zeroes their original positions, then reinjects the adjusted packet with `hid_report_raw_event()`.
- Dependencies/integration: pure raw-event transform layered on generic HID keyboard handling; matched to one Primax keyboard ID.
- Risks/study notes: the transform assumes the standard boot-keyboard style packet layout where `data[0]` is the modifier byte and payload starts after byte 1. Unknown report IDs are logged and passed through.
