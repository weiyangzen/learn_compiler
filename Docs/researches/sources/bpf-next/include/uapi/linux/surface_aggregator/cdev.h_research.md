# Research: sources/bpf-next/include/uapi/linux/surface_aggregator/cdev.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/surface_aggregator/cdev.h`
Purpose: SSAM EC direct-access misc-device ABI for debugging/development. Important symbols: request flags enum, packed request/notifier/event descriptor structs, flexible `struct ssam_cdev_event`, and ioctls for request submission, notifier register/unregister, and event enable/disable; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: low-level userspace bridge to Surface System Aggregator messaging/events. Risks/study: packed nested structs plus `__u64` userspace pointers make layout exactness critical, and request flags encode semantic constraints (`HAS_RESPONSE` vs `UNSEQUENCED`).
