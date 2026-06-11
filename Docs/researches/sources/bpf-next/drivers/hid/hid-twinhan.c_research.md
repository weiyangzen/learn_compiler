# Research: sources/bpf-next/drivers/hid/hid-twinhan.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-twinhan.c`
Purpose: translates TwinHan IR remote keyboard-page usages into meaningful remote-control keycodes and suppresses synthetic modifier bytes used to encode combo buttons.

Important symbols/configuration: `twinhan_input_mapping()` accepts only `HID_UP_KEYBOARD`; maps many usage IDs to remote keys (`KEY_EPG`, `KEY_RECORD`, `KEY_CHANNELUP`, etc.); returns `-1` for extra modifier usages `0x0e0..0x0e7` so they are discarded.

Dependencies/integration: input-mapping-only HID driver for a single TwinHan device ID.

Risks: combo-button handling is hardcoded around observed encodings for power/volume; returning `-1` to kill usages is deliberate but can hide future legitimate modifier data on variant hardware. Study notes: helpful example where a HID keyboard-like device is repurposed into a remote by remapping and selectively dropping raw keys.
