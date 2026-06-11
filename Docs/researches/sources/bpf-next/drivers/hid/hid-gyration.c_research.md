# Research: sources/bpf-next/drivers/hid/hid-gyration.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-gyration.c`
Purpose: small quirk driver for Gyration remotes, remapping vendor usages and synthesizing a button pulse for a generic desktop usage.

- Important symbols/config: `gyration_input_mapping()` maps Logitech-vendor-page usages to Linux keys like `KEY_DVD`, `KEY_RED`, etc.; `gyration_event()` special-cases generic desktop usage `0x82`.
- Dependencies: HID mapping helpers, input repeat capability.
- Integration role: the driver relies mostly on default HID parsing but overrides selected usages before they reach input.
- Risks: usage handling is sparse and hard-coded; unrecognized vendor usages fall through to generic mapping.
- Study notes: very lightweight “special keys only” HID quirk driver.
