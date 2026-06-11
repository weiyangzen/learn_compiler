# Research: sources/bpf-next/drivers/input/joystick/grip_mp.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/grip_mp.c`
- Purpose: Gravis Grip Multiport hub driver for up to four attached digital pads/joysticks behind one gameport multiport.
- Important symbols/config: `mp_io()` implements the low-level framed packet exchange and optional outbound command transmission; `multiport_init()` sends the long magic init sequence; `grip_port` stores per-slot mode/state and `register_slot()` creates input devices on demand.
- Dependencies/integration: raw gameport polling, slot discovery/reset handling, dynamic child device registration, timerless polling via gameport poll handler.
- Risks/study notes: `grip->port[i]` is dereferenced throughout but this file does not show allocation of those `grip_port` objects, making initialization of `port[]` a critical study point; packet/parity logic is intricate and very timing-sensitive; slot hotplug/remove is emulated by protocol resets rather than a separate bus model.
