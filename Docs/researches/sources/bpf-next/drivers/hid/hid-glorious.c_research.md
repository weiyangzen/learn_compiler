# Research: sources/bpf-next/drivers/hid/hid-glorious.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-glorious.c`
Purpose: HID driver for Glorious mice, mainly fixing broken report descriptors and normalizing device names.

- Important symbols/config: `glorious_report_fixup()` patches specific byte offsets for Model O/O-/D consumer reports and Model I keyboard usage minimum; `glorious_update_name()` maps product IDs to user-facing names.
- Dependencies: HID descriptor fixup, vendor/product IDs from `hid-ids.h`.
- Integration role: `glorious_probe()` sets `HID_QUIRK_INPUT_PER_APP`, parses HID, rewrites `hdev->name`, and starts the device.
- Risks: descriptor patching is hard-coded by descriptor size and offsets, so firmware changes can silently break matching.
- Study notes: compact example of one driver serving multiple closely related devices with both descriptor and presentation fixes.
