# Research: sources/bpf-next/drivers/hid/hid-zpff.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-zpff.c`
- Purpose: Adds force-feedback support for selected Zeroplus USB devices when `CONFIG_ZEROPLUS_FF` is enabled.
- Important symbols: `struct zpff_device` stores the chosen HID output report; `zpff_init()` validates output fields, creates a memless FF device, initializes report bytes, and submits an initial `SET_REPORT`; `zpff_play()` scales strong/weak magnitudes to 7-bit values and writes them into report fields 2 and 3.
- Dependencies: HID/input core, report validation/request helpers, and `CONFIG_ZEROPLUS_FF` build gating.
- Integration role: `zp_probe()` starts generic HID handling with force-feedback connection disabled (`HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`) and then layers custom FF initialization on top.
- Risks: Assumes the first HID input and specific output report field indices/layout are stable across supported devices. The comment already notes datasheet/device disagreement on left/right motor ordering. `zp_probe()` ignores the return from `zpff_init()`, so FF init failures do not fail device probe.
- Study notes: Good example of HID report-field level FF implementation instead of raw output-byte construction.
