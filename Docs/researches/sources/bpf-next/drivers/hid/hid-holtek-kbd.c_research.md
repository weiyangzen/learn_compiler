# Research: sources/bpf-next/drivers/hid/hid-holtek-kbd.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-holtek-kbd.c`
Purpose: fixes a broken Holtek keyboard report descriptor and reroutes LED output events to the keyboard’s boot interface.

- Important symbols/config: `holtek_kbd_rdesc_fixed` replaces the original descriptor for interface 1; `holtek_kbd_input_event()` forwards LED events to interface 0’s input device.
- Dependencies: USB interface numbering, HID report fixup, input `event` callback override, `usbhid` USB helpers.
- Integration role: on interface 1, `report_fixup` substitutes a corrected descriptor with sane consumer range plus an LED output block. `probe()` starts the device and then rewrites `input->event` handlers so lock LEDs are sent to the boot interface.
- Risks: depends on multi-interface device layout and interface numbers 0/1; input-event redirection assumes boot interface/input device exists and is initialized.
- Study notes: notable because it fixes both parsing and outbound LED transport, not just inbound usage interpretation.
