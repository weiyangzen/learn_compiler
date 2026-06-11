# Research: sources/bpf-next/drivers/hid/Makefile

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/Makefile`
Build map for the HID subsystem. `hid.o` is assembled from `hid-core.o`, `hid-input.o`, `hid-quirks.o`, plus optional `hid-debug.o`, `hid-haptic.o`, and `hidraw.o`; individual `obj-$(CONFIG_...)` lines map Kconfig symbols to driver objects and subdirectories. Integration role is to encode composition rules for multi-object drivers such as `hid-logitech`, `hid-picolcd`, `hid-uclogic`, `wacom`, and to descend into `bpf/`, `usbhid/`, `i2c-hid/`, `amd-sfh-hid/`, etc. Risk/study point: symbol-to-object naming is not always obvious (`HID_ACRUX` -> `hid-axff.o`, `HID_DRAGONRISE` -> `hid-dr.o`), so cross-checking Kconfig against Makefile is necessary when tracing module ownership.
