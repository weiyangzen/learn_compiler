# Research: sources/bpf-next/include/uapi/linux/eventfd.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/eventfd.h`
- Purpose: minimal UAPI for `eventfd(2)` creation flags.
- Important symbols: `EFD_SEMAPHORE`, `EFD_CLOEXEC`, `EFD_NONBLOCK`; the latter two alias `O_CLOEXEC` and `O_NONBLOCK` from `<linux/fcntl.h>`.
- Dependencies/integration/risk: tiny wrapper around fcntl flags, so ABI compatibility depends on those aliases staying consistent. Study note: this header exposes flags only, not any eventfd struct ABI.
