# Research: sources/bpf-next/net/bluetooth/hidp/Makefile

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hidp/Makefile`
This is the build definition for the HIDP subsystem.

- Purpose: compile `hidp.o` when `CONFIG_BT_HIDP` is enabled.
- Important configuration:
  - `hidp-objs := core.o sock.o`: the module is split between protocol/session logic and socket/ioctl plumbing.
- Integration role: defines object composition only; no runtime behavior.
- Study notes:
  - Useful as the top-level map for source navigation: `core.c` holds session/device logic, `sock.c` holds control plane entry points.
