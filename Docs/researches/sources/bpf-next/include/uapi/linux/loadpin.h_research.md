# Research: sources/bpf-next/include/uapi/linux/loadpin.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/loadpin.h`
- Purpose: one-ioctl UAPI for configuring LoadPin trusted dm-verity root digests through securityfs.
- Important symbols: `LOADPIN_IOC_MAGIC`, `LOADPIN_IOC_SET_TRUSTED_VERITY_DIGESTS`.
- Dependencies/configuration: expects the ioctl to be issued against the `securityfs` file `loadpin/dm-verity`; payload is a file descriptor from which ASCII digest lines are read.
- Integration role: enables a userspace policy manager to seed the set of verity roots LoadPin should trust.
- Risks: interface is extremely narrow and tied to securityfs object placement and text-file formatting; misuse is more likely operational than structural.
- Study notes: the comment fully defines the contract; there are no helper structs, so the only thing to track is ioctl target and fd content format.
