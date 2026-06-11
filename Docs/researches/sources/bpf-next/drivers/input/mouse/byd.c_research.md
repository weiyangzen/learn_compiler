# Research: sources/bpf-next/drivers/input/mouse/byd.c

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/byd.c`
- Purpose: PS/2 BYD touchpad driver using vendor-specific initialization to enable absolute packets while still consuming relative-motion packets.
- Important symbols/configuration: Many `BYD_CMD_SET_*` constants mirror reverse-engineered Windows commands; `BYD_PACKET_*` constants classify packet types; `byd_reset_touchpad()` sends the full initialization sequence, disables built-in gestures, and enables absolute mode; `byd_process_byte()` handles 4-byte packets and synthesizes absolute coordinates from absolute-start and relative-motion data.
- Dependencies: `psmouse`/`libps2` core, Linux input ABS/KEY APIs, timers, and `byd.h` entrypoints.
- Integration role: `byd_detect()` verifies a signature via repeated `SETRES`/`GETINFO`; `byd_init()` resets the device, installs protocol hooks, changes the default mouse capabilities to absolute touchpad semantics, and disables relative reporting on the input device.
- Risks: The implementation is explicitly reverse-engineered and heuristic. Absolute position is only trusted at touch start; subsequent coordinates are integrated from velocity using fixed `BYD_DT`, so drift and discontinuities are intrinsic risks. Many gesture packet codes are defined but currently treated as unrecognized bad packets.
- Study notes: The timer-based `byd_clear_touch()` behavior is part of the UX model, not just cleanup: it clears touch state after inactivity and recenters the internal absolute cursor to reduce awkward button-press behavior.
