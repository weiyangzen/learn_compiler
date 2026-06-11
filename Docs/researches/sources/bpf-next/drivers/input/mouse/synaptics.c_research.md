# Research: sources/bpf-next/drivers/input/mouse/synaptics.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/synaptics.c`
- Purpose: main PS/2 Synaptics touchpad driver; handles device detection, capability queries, PS/2 absolute/relative packet decoding, pass-through TrackPoint support, DMI/PNP quirks, and optional SMBus/InterTouch handoff.
- Important symbols/config: `synaptics_detect()`, `synaptics_query_hardware()`, `synaptics_set_mode()`, `synaptics_process_byte()`, `synaptics_process_packet()`, `synaptics_setup_intertouch()`; feature blocks are compiled under `CONFIG_MOUSE_PS2_SYNAPTICS` and `CONFIG_MOUSE_PS2_SYNAPTICS_SMBUS`; PNP/DMI tables gate clickpad/topbuttonpad/ForcePad/OLPC/Toshiba/Cr-48 behavior.
- Dependencies/integration/risk: depends on `psmouse`, `libps2`, serio, input-mt, DMI, RMI/SMBus helpers, and bitfield macros from `synaptics.h`; integrates by configuring `psmouse` callbacks and optionally creating a pass-through serio child or SMBus companion; risk areas are firmware-specific packet quirks, mixed button semantics on clickpads/ForcePads, capability-query failure paths that degrade with warnings instead of hard failure, and dense conditional behavior around extended caps and AGM/image-sensor modes.
