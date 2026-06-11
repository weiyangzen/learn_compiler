# Research: sources/bpf-next/drivers/input/joystick/iforce/Makefile

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/Makefile`
- Purpose: build wiring for the I-Force driver family.
- Important symbols/config: `iforce-y := iforce-ff.o iforce-main.o iforce-packets.o` builds the common core into `iforce.o`; `iforce-serio.o` and `iforce-usb.o` are separately enabled by their config symbols.
- Dependencies/integration: the core object is always built when `CONFIG_JOYSTICK_IFORCE` is set; transport drivers layer on top rather than being compiled into the core list.
- Risks/study notes: this split matches the `iforce_xport_ops` abstraction in the C code and is the main dependency map for navigating the subsystem.
