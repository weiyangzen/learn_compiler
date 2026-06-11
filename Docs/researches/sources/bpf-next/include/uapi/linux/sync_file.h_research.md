# Research: sources/bpf-next/include/uapi/linux/sync_file.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sync_file.h`
Purpose: sync fence/sync_file userspace ABI. Important symbols: `sync_merge_data`, `sync_fence_info`, `sync_file_info`, `sync_set_deadline`, and ioctls `SYNC_IOC_MERGE`, `SYNC_IOC_FILE_INFO`, `SYNC_IOC_SET_DEADLINE`; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: graphics/media userspace can merge fences, introspect component fences, and provide deadline hints. Risks/study: structs use fixed 64-bit alignment/padding fields that must stay zeroed, and the comments note burned ioctl numbers from an earlier API change.
