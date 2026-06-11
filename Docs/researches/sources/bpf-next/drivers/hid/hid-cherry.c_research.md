# Research: sources/bpf-next/drivers/hid/hid-cherry.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-cherry.c`
- Purpose: Fixes Cherry Cymotion report descriptors and remaps three consumer usages to programmable key events.
- Important symbols/config: `ch_report_fixup` patches bytes at offsets 11/12 and 16/17 to change invalid usage values; `ch_input_mapping` maps consumer usages `0x301`..`0x303` to `KEY_PROG1`..`KEY_PROG3`.
- Dependencies: HID core generic handling through `report_fixup` and `input_mapping`.
- Integration role: very thin specialization layer for two Cherry device IDs.
- Risks/study notes: like other offset-based fixups, safe only for the exact known descriptors.
