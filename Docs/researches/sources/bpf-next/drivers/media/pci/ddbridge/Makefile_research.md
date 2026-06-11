# Research: sources/bpf-next/drivers/media/pci/ddbridge/Makefile

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/Makefile`
Purpose: build recipe for the `ddbridge` driver objects.

Important symbols/configuration: `ddbridge-objs := ddbridge-main.o ddbridge-core.o ddbridge-ci.o ddbridge-hw.o ddbridge-i2c.o ddbridge-max.o ddbridge-mci.o ddbridge-sx8.o`; `obj-$(CONFIG_DVB_DDBRIDGE) += ddbridge.o ddbridge-dummy-fe.o`; include-path `ccflags-y` for media frontend/tuner headers.

Dependencies: Kbuild, source files listed above, selected config symbol `CONFIG_DVB_DDBRIDGE`.

Integration role: assembles the monolithic `ddbridge` module plus a dummy frontend object when enabled.

Risks: added include paths couple this subtree to frontend/tuner directory layout.

Study notes: `ddbridge-ci.c` is compiled into the main module, not a standalone component.
