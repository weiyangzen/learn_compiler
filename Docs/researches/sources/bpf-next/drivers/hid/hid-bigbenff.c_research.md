# Research: sources/bpf-next/drivers/hid/hid-bigbenff.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-bigbenff.c`
- Purpose: Replaces a broken gamepad descriptor and adds both rumble and four LED endpoints for a BigBen PS3-compatible pad.
- Important symbols/config: fixed descriptor `pid0902_rdesc_fixed`; `struct bigben_device` tracks LED bitmask, rumble state, removal state, and a single worker; output report uses byte 0 as message type (`0x01` LED, `0x02` rumble).
- Dependencies: HID report fixup and output-report helpers, input memless FF, LED classdev registration, workqueue/spinlock coordination.
- Integration role: `probe` parses/starts without generic FF, validates an 8-byte output report, registers FF and four LED class devices, seeds default state (`LED1` on), and schedules worker to push both LED and FF state.
- Risks/study notes: worker reuses one shared output report buffer/state for two message types, so serialized workqueue behavior is important; descriptor replacement is all-or-nothing by exact original size.
