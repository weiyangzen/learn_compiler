# Research: sources/bpf-next/drivers/hid/hid-lg3ff.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg3ff.c`
- Purpose: force-feedback support for the Logitech Flight System G940 joystick.
- Important symbols/config: `hid_lg3ff_play()` only implements `FF_CONSTANT`, writing X/Y constant-force bytes into a large output report after clearing the whole report buffer; `hid_lg3ff_set_autocenter()` sends a fixed “autocenter” command shape; `lg3ff_init()` validates a report with at least 35 values, enables `FF_CONSTANT` and `FF_AUTOCENTER`, and installs a memless handler.
- Dependencies: HID output report access and the input memless FF framework.
- Integration role: selected by `hid-lg.c` for `LG_FF3` devices. It modifies the first HID input device’s FF capability bits and hooks `dev->ff->set_autocenter`.
- Risks: `hid_lg3ff_set_autocenter()` ignores its `magnitude` argument in the visible implementation; only constant force is implemented despite comments hinting at richer effects; correctness depends on the device exposing the expected first output report layout.
- Study notes: most of the file is protocol commentary. The actual implementation is narrow: one effect type plus a fixed autocenter packet.
