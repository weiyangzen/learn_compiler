# Research: sources/bpf-next/include/uapi/linux/ntsync.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/ntsync.h`
Purpose: userspace ABI for emulating Windows NT synchronization primitives in the kernel. It defines creation/read/update structs for semaphores, mutexes, and events (`ntsync_*_args`), wait control via `struct ntsync_wait_args`, `NTSYNC_MAX_WAIT_COUNT`, and a full ioctl set for create/wait/release/set/reset operations. Risks/study: wait ABI is pointer-count based (`objs`, `count`) and mixes ownership/alert semantics into one struct, so compat and validation errors are easy if userspace assumes looser Windows behavior than the kernel implements.
