# Research: sources/bpf-next/include/uapi/linux/watch_queue.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/watch_queue.h`
Purpose: notification-pipe/watch-queue ABI for event delivery and filtering. Important symbols are `O_NOTIFICATION_PIPE`, queue ioctls, notification type/subtype enums, `struct watch_notification`, filter structs with subtype bitmaps, removal extension, and `struct key_notification`. Dependencies: `types.h`, `fcntl.h`, `ioctl.h`; integration role is generic kernel-to-userspace event transport. Risks: `watch_notification` uses bitfields in a 32-bit word and variable-length record interpretation via `WATCH_INFO_LENGTH`, so parser portability and bounds checking matter.
