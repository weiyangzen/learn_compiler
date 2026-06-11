# Research: sources/bpf-next/drivers/input/mouse/psmouse.h

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/psmouse.h`
Purpose: shared core header defining PS/2 command codes, protocol/state enums, `struct psmouse_protocol`, `struct psmouse`, common helpers, logging macros, attribute helpers/macros, and SMBus support declarations. Important symbols include the command constants (`PSMOUSE_CMD_*`), protocol types (`PSMOUSE_*`), state machine enums, callback fields in `struct psmouse`, and `PSMOUSE_DEFINE_*` macros used by multiple drivers to build sysfs attributes. Dependencies are input, serio, and optional SMBus/I2C forward declarations. Integration role: this is the common ABI for the whole `drivers/input/mouse` PS/2 stack. Study notes: many drivers rely on `private`, packet buffer sizing, and callback replacement; the attr macros encapsulate per-protocol sysfs plumbing with optional “protect” behavior.
