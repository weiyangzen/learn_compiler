# Research: sources/bpf-next/include/uapi/linux/lirc.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/lirc.h`
- Purpose: UAPI for Linux infrared remote-control devices, modes, events, protocol IDs, and driver ioctls.
- Important symbols: MODE2 encodings (`LIRC_MODE2_*`, `LIRC_SPACE/PULSE/...`), capability flags `LIRC_CAN_*`, ioctls `LIRC_GET_*` / `LIRC_SET_*`, `struct lirc_scancode`, `enum rc_proto`.
- Dependencies/configuration: depends on `linux/ioctl.h` and fixed-width types; userspace reads/writes either raw pulse timing words or structured scancodes depending on mode.
- Integration role: supports infrared receive/transmit configuration and decoded scancode I/O for `lircd`-style stacks.
- Risks: several capability flags are legacy no-ops kept only for build compatibility; `lirc_t` is just `int`, so code relying on a different width would be wrong.
- Study notes: separate the API into three parts: raw timing word format, capability negotiation, and structured scancode/protocol mode.
