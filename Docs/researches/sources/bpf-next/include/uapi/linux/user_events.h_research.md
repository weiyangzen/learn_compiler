# Research: sources/bpf-next/include/uapi/linux/user_events.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/user_events.h`
Userspace tracing event registration ABI. It defines naming constants, `DYN_LOC`, registration flags, packed `struct user_reg`/`user_unreg`, and ioctls `DIAG_IOCSREG`, `DIAG_IOCSDEL`, `DIAG_IOCSUNREG`. Dependencies are `<linux/types.h>` and `<linux/ioctl.h>`; integration is with user event producers registering dynamic tracepoints and receiving `write_index` plus enable-bit updates. Risks are forward-compatibility via `size` fields, pointer-as-`__u64` usage, and the explicit note that flags at/above `USER_EVENT_REG_MAX` are non-ABI.
