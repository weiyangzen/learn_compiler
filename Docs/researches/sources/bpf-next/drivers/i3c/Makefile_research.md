# Research: sources/bpf-next/drivers/i3c/Makefile

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/Makefile`
- Purpose: build glue for the I3C core.
- Important symbols/config: `i3c-y := device.o master.o`; `obj-$(CONFIG_I3C) += i3c.o` builds the core object and `master/` subdirectory.
- Dependencies: gated entirely by `CONFIG_I3C`.
- Integration role: couples the exported device-facing APIs in `device.c` with the core bus/master implementation in `master.c`.
- Risks: none in logic; it is straightforward build composition.
- Study notes: the split implies `device.o` is the public API layer and `master.o` holds the actual subsystem state machine.
