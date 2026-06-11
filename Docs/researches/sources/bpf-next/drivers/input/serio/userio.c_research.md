# Research: sources/bpf-next/drivers/input/serio/userio.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/serio/userio.c`
- Purpose: virtual serio device bridge controlled from userspace through `/dev/userio`.
- Important symbols/config: `struct userio_device` contains a userspace-facing ring buffer, waitqueue, mutex, running state, and owned `struct serio`; supported commands are `USERIO_CMD_REGISTER`, `USERIO_CMD_SET_PORT_TYPE`, and `USERIO_CMD_SEND_INTERRUPT`.
- Dependencies/integration: uses a miscdevice (`USERIO_MINOR`) for control/data exchange; once registered, the embedded serio port participates in normal serio matching and can receive bytes back through `userio_device_write()`.
- Risks/study notes: transmit-to-userspace buffer is only 16 bytes and overflow only logs a warning; registration is one-way per open fd (`running` gates type changes and unregister is deferred to release); userspace must set a nonzero `serio->id.type` before `REGISTER` or the port is rejected.
