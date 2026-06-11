# Research: sources/bpf-next/drivers/input/touchscreen/htcpen.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/htcpen.c`
- Purpose: ISA touchscreen driver for the HTC Shift embedded controller.
- Important symbols: direct I/O-port reads/writes in `htcpen_interrupt()`, optional module params `invert_x`/`invert_y`, DMI gate to Shift hardware, and ISA probe/remove hooks.
- Dependencies/integration: ISA bus, fixed IRQ 3 and port ranges, DMI matching, input core, and optional PM callbacks.
- Risks/study notes: hardware addresses and IRQ are fixed; driver does raw port IO with minimal abstraction; coordinate validity check is very narrow (`x != X_AXIS_MAX && x != 0`).
