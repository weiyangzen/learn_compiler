# Research: sources/bpf-next/include/xen/xenbus_dev.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/xenbus_dev.h`
- Purpose: ioctl definitions for `/dev/xen/xenbus_backend`.
- Important symbols: `IOCTL_XENBUS_BACKEND_EVTCHN` and `IOCTL_XENBUS_BACKEND_SETUP`.
- Dependencies/integration: Linux ioctl encoding only; intended for userspace/backend tooling.
- Risks: ABI is just command numbers here; semantics live elsewhere, so this header alone is insufficient to implement a client safely.
- Study notes: extremely small but user-visible ABI.
