# Research: sources/bpf-next/include/uapi/linux/sonypi.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sonypi.h`
Purpose: VAIO Sony Programmable I/O userspace ABI for `/dev/sonypi`. Key content: large fixed event-code namespace, brightness/battery/bluetooth/fan/temp ioctls, and battery flag bits; depends on `<linux/types.h>` and ioctl macros from transitive includes. Integration: event readers and hardware-control utilities consume these constants directly. Risks/study: many events are marked obsolete but kept for ABI, and ioctl payload widths (`__u8`, `__u16`) must be honored exactly.
