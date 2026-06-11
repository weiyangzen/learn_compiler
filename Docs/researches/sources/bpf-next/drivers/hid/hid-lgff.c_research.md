# Research: sources/bpf-next/drivers/hid/hid-lgff.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lgff.c`
- Purpose: older Logitech FF backend for HID-compliant force-feedback devices such as WingMan Cordless RumblePad and Force 3D variants.
- Important symbols/config: local `devices[]` maps vendor/product IDs to supported FF capability sets (`ff_rumble`, `ff_joystick`, `ff_joystick_ac`); `hid_lgff_play()` emits either constant-force (`0x51`) or rumble (`0x42`) reports; `hid_lgff_set_autocenter()` sends a simple autocenter configuration packet; `lgff_init()` validates a 7-value output report, sets capability bits, and installs memless FF.
- Dependencies: HID output report access and the input FF memless framework; exposed to the main Logitech driver through `hid-lg.h`.
- Integration role: selected by `hid-lg.c` for `LG_FF` devices. It enhances the first input device with FF support based on a local product table.
- Risks: hard-coded to a single report format and the first output report; capability selection is based on a second local ID table rather than the main probe table, so both tables must stay consistent.
- Study notes: this is the legacy/general FF path. `hid-lg2ff.c` and `hid-lg4ff.c` exist because newer rumble pads and wheels needed different wire protocols and more state.
