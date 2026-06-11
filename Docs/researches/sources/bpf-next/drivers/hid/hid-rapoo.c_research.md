# Research: sources/bpf-next/drivers/hid/hid-rapoo.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-rapoo.c`
Purpose: tiny HID driver for a Rapoo 2.4G receiver that exposes browser back/forward buttons through an auxiliary input device. It only adds behavior on USB interface 1.

Important symbols/configuration: `rapoo_probe()` parses and starts generic HID handling, filters on `bInterfaceNumber == 1`, allocates a managed `input_dev`, and registers `KEY_BACK`/`KEY_FORWARD`; `rapoo_raw_event()` watches report ID 1 and decodes button bits `0x08`/`0x10`. Dependencies are standard HID, input, and USB interface accessors.

Integration role and risks: it layers an extra input device on top of default HID processing rather than replacing it. Main risk is report-format coupling: it assumes `data[1]` contains Rapoo button bits and silently ignores other interfaces or report layouts.

Study notes: this is a minimal example of using `raw_event` to synthesize Linux input events without custom HID report remapping.
