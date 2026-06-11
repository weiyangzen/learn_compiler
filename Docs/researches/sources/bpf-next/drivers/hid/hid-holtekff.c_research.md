# Research: sources/bpf-next/drivers/hid/hid-holtekff.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-holtekff.c`
Purpose: force-feedback support for Holtek On Line Grip gamepads.

- Important symbols/config: built under `CONFIG_HOLTEK_FF`; `HOLTEKFF_MSG_LENGTH` is 7-byte device command size; `holtekff_send()` writes command bytes into the output field; `holtekff_play()` converts rumble magnitudes into one device effect plus a start command.
- Dependencies: HID output reports, memless FF, fixed device command protocol documented in comments.
- Integration role: `holtek_probe()` parses/starts HID without generic FF, then `holtekff_init()` validates the first output report layout, sends device init stop commands, and registers `FF_RUMBLE`.
- Risks: protocol understanding is incomplete by comment admission; assumes exact 7-byte first output report; left/right motors collapse into a single 4-bit magnitude.
- Study notes: useful for seeing how Linux FF can wrap a vendor-defined command protocol rather than standard HID PID.
