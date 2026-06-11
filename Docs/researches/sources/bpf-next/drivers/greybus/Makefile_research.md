# Research: sources/bpf-next/drivers/greybus/Makefile

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/greybus/Makefile`
Object aggregation for the Greybus core and optional host drivers. `greybus-y` lists the core source files, `ccflags-y += -I$(src)` supports local trace includes, and config-gated modules `gb-beagleplay.o` and `gb-es2.o` are added separately.

Its integration role is the central build manifest for the subsystem. Risk is routine object/config drift if the source list and Kconfig fall out of sync.
