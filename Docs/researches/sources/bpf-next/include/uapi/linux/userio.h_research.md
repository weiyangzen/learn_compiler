# Research: sources/bpf-next/include/uapi/linux/userio.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/userio.h`
Purpose: tiny UAPI for `/dev/userio`, the userspace control channel for virtual `serio` devices.

- Important symbols: `enum userio_cmd_type` defines the command set (`REGISTER`, `SET_PORT_TYPE`, `SEND_INTERRUPT`); `struct userio_cmd` is the 2-byte wire format (`type`, `data`).
- Dependencies: `linux/types.h` for fixed-width UAPI integers.
- Integration role: userspace writes `struct userio_cmd` instances to the driver; the explicit `__packed__` is the ABI guarantee across architectures.
- Risks: the ABI is intentionally minimal, so semantics are encoded mostly by command type; callers must not rely on enum layout, only on the `__u8 type` field values.
- Study notes: this is a pure transport header; the meaning of `data` depends on the command and is not self-describing here.
