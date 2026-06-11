# Research: sources/bpf-next/drivers/hid/bpf/progs/XPPen__Deco02.bpf.c

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__Deco02.bpf.c`
- Purpose: HID-BPF rewrite for Deco 02’s main 188-byte descriptor so the exposed keyboard/dial interface becomes a proper tablet-pad report while preserving pen functionality.
- Important symbols/configuration: `RDESC_SIZE_PAD`, `REPORT_SIZE_PAD`, `REPORT_ID_BUTTONS`, `PAD_BUTTON_COUNT`, `RDESC_KEYBOARD_OFFSET`, `fixed_rdesc_pad[]`, `xppen_deco02_rdesc_fixup`, `xppen_deco02_device_event`, `probe`.
- Dependencies: depends on `hid_report_helpers.h` macros such as `Usage_*`, `Collection*`, and `FixedSizeVendorReport(...)`, plus the shared HID-BPF helper layer.
- Integration role: the replacement descriptor embeds a copy of the original pen report, then appends a new keypad/tablet-function-keys application collection where byte 1 becomes a relative dial and byte 2 becomes a six-button bitmask. The device-event hook rewrites incoming report ID `3` keyboard events into that new format.
- Risks: the event mapping assumes the original key/dial codes are stable and only scans bytes `2..7`; `dial_code` is stored in `__u8` even though `-1` is used semantically for counterclockwise motion; the odd `BIT(05)` spelling is valid C but easy to misread; `RDESC_KEYBOARD_OFFSET` is defined but unused in the visible code.
- Study notes: this file explicitly sacrifices modifier-byte fidelity by reusing byte 1 for the wheel. That is acceptable here because the comments argue the original keyboard encoding is already lossy and abnormal for combo presses.
