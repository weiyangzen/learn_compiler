# Research: sources/bpf-next/net/bluetooth/hidp/hidp.h

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hidp/hidp.h`
This header defines HIDP protocol constants, ioctl ABI, and the in-kernel `hidp_session` state structure.

- Purpose: centralize HIDP wire constants, userspace ioctl payloads, and shared function declarations.
- Important symbols/configuration:
  - Wire protocol constants: transaction masks/types, handshake codes, control opcodes, report type values.
  - Userspace ABI: `HIDPCONNADD`, `HIDPCONNDEL`, `HIDPGETCONNLIST`, `HIDPGETCONNINFO`; structs `hidp_connadd_req`, `hidp_conndel_req`, `hidp_conninfo`, `hidp_connlist_req`.
  - Internal flags/state: `HIDP_VIRTUAL_CABLE_UNPLUG`, `HIDP_BOOT_PROTOCOL_MODE`, wait flags, `enum hidp_session_state`.
  - `struct hidp_session`: combines connection refs, sockets, transmit queues, timer, HID/input device pointers, report wait state, and temporary input buffer.
- Dependencies: includes HID, kref, Bluetooth, and L2CAP headers; ABI uses `__user` pointers.
- Integration role: shared contract between `core.c`, `sock.c`, and HIDP userspace tooling.
- Risks:
  - The ioctl structs are ABI-stable surface area; field layout matters.
  - `HIDP_DATA_RTYPE_OUPUT` is misspelled but consistently used, so it is effectively part of internal protocol naming.
- Study notes:
  - Treat the ioctl structs and flag bits as the key external interface.
  - `hidp_session` explains most concurrency and ownership choices in `core.c`.
