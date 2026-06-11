# Research: sources/bpf-next/drivers/hid/hid-axff.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-axff.c`
- Purpose: Adds rumble force-feedback support for ACRUX game controllers while leaving baseline HID input handling to hid-core.
- Important symbols/config: `CONFIG_HID_ACRUX_FF` gates FF support; `struct axff_device` stores the output report; `axff_play` scales strong/weak magnitudes to 8-bit values and alternates them across report fields.
- Dependencies: HID output reports, input memless FF (`input_ff_create_memless`), hid-core start/open/close helpers.
- Integration role: `ax_probe` parses and starts the device without generic FF, attempts `axff_init`, then immediately `hid_hw_open`s because the device otherwise “goes into a coma”; failure to enable FF is downgraded to a warning.
- Risks/study notes: assumes first output report layout is usable for rumble and uses field-count heuristics; special-case product `0xf705` bypasses the “at least 4 fields” check, so protocol differences there deserve attention.
