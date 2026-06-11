# Research: sources/bpf-next/include/uapi/linux/inotify.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/inotify.h`
- Purpose: inode-based filesystem notification ABI.
- Important symbols: `struct inotify_event`; watch/event bits `IN_*`; helper masks `IN_CLOSE`, `IN_MOVE`, `IN_ALL_EVENTS`; `IN_CLOEXEC`, `IN_NONBLOCK`; `INOTIFY_IOC_SETNEXTWD`.
- Dependencies/integration: depends on `linux/fcntl.h` and `linux/types.h`; read format used by inotify file descriptors.
- Risks: `name[]` is variable-length and only meaningful for directory watches/events carrying child names; `cookie` pairs rename events. Masks mix watch criteria, returned flags, and init flags, so callers must separate contexts.
- Study notes: event stream is append-only record format; userland parsers must walk by `sizeof(struct inotify_event)+len`.
