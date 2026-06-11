# Research: sources/bpf-next/drivers/char/xillybus/xillybus_class.h

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillybus_class.h`
- Purpose: header for the shared Xillybus class helpers.
- Important symbols/config: prototypes for init/cleanup/inode lookup against the class-managed cdev ranges.
- Dependencies/integration: lightweight bridge between transport/core drivers and `xillybus_class.c`.
- Risks/study notes: the API exposes opaque `private_data` lookup by inode, so lifetime guarantees come from the caller’s own device/kref discipline.
