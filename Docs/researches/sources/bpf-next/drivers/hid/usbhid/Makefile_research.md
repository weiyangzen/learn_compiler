# Research: sources/bpf-next/drivers/hid/usbhid/Makefile

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/usbhid/Makefile`
Purpose: object composition for the USB HID subsystem.

Important symbols/configuration: `usbhid-y := hid-core.o`, optional `hiddev.o` and `hid-pidff.o`, plus standalone `usbkbd.o` and `usbmouse.o`.

Dependencies: direct mapping from Kconfig symbols to transport/feature objects.

Integration role: shows that `hid-core.c` is the core of the `usbhid` module and that hiddev/PID support extend that same module rather than separate transports.

Risks: none beyond standard build wiring.

Study notes: useful for understanding that `hid-core.c` owns module init/exit for `usbhid`.
