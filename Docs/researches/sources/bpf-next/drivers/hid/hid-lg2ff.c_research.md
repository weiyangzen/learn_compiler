# Research: sources/bpf-next/drivers/hid/hid-lg2ff.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg2ff.c`
- Purpose: force-feedback implementation for Logitech RumblePad/RumblePad 2 style devices using memless FF and a fixed output report layout.
- Important symbols/config: `struct lg2ff_device` stores the output `hid_report`; `play_effect()` maps Linux rumble magnitudes to two 8-bit motor strengths and emits either command `0x51` or stop command `0xf3`; `lg2ff_init()` validates a 7-value output report, enables `FF_RUMBLE`, creates the memless FF handler, and sends an initial neutral report.
- Dependencies: HID output reports, input FF memless framework, and `hid-lg.h` declaration path.
- Integration role: called from `hid-lg.c` when the device quirk includes `LG_FF2`. It assumes the first HID input device is the one to augment with FF capability.
- Risks: protocol handling is entirely hard-coded to a single report shape and field layout; it assumes the first input and the output report `(report id 0, field 0, 7 values)` are the correct targets.
- Study notes: this is the simplest Logitech FF backend. Compare it with `hid-lgff.c` for older devices and `hid-lg4ff.c` for wheel-specific state and sysfs controls.
