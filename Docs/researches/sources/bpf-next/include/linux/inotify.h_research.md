# Research: sources/bpf-next/include/linux/inotify.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/inotify.h`
Purpose: small kernel-side augmentation over UAPI inotify definitions.  
Important symbols: `ALL_INOTIFY_BITS`, the aggregate of all supported inotify event/mask flags.  
Dependencies/integration: useful for mask validation or filtering in fs/notification code.  
Risks/study notes: this macro must stay synchronized with UAPI flag space; omission/addition bugs would affect event mask handling.
