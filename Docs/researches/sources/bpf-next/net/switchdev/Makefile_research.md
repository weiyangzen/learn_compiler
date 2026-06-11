# Research: sources/bpf-next/net/switchdev/Makefile

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/switchdev/Makefile`
- Purpose: builds the switchdev core.
- Configuration: unconditional `obj-y += switchdev.o` within this directory, so inclusion is controlled by the parent Kconfig selection rather than per-object conditions here.
- Integration role: indicates the subsystem’s implementation is concentrated in a single compilation unit.
- Study note: useful signal that public API breadth is larger than the file count suggests; most switchdev control flow lives in `switchdev.c`.
