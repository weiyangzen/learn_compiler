# Research: sources/bpf-next/include/uapi/linux/errqueue.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/errqueue.h`
- Socket error-queue/timestamping UAPI: `sock_extended_err`, RFC4884 extension payload, origin/code constants, offender accessor macro, and timestamp cmsg structs `scm_timestamping` plus y2038-safe `scm_timestamping64`.
- Integration is ancillary data returned by `recvmsg()` for network errors and timestamping; the main risk is dual userspace/kernel time layout and interpreting `ee_info` together with the timestamping type enum.
