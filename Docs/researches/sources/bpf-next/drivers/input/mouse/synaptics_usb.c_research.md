# Research: sources/bpf-next/drivers/input/mouse/synaptics_usb.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/synaptics_usb.c`
- Purpose: USB Synaptics driver for touchpads, sticks, touchscreens, cPad/display variants, using alternate USB interface settings and interrupt URBs.
- Important symbols/config: product IDs and `SYNUSB_*` flags classify device type; `synusb_report_touchpad()`, `synusb_report_stick()`, `synusb_irq()`, `synusb_open/close()`, and `synusb_probe()` implement I/O and input registration.
- Dependencies/integration/risk: depends on USB core, autosuspend, input core, and endpoint discovery; integrates as a `usb_driver` and maps device classes onto absolute or relative input capabilities; risk areas are lightly-tested stick/touchscreen paths, fixed 8-byte packet assumptions, alternate-setting selection, and dual-role combo-device logic keyed on interface number.
