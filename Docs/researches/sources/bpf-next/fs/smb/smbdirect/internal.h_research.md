# Research: sources/bpf-next/fs/smb/smbdirect/internal.h

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/internal.h`
- Purpose: internal subsystem header exposing global state, cross-file prototypes, cleanup macros, and shared includes.
- Important symbols/configuration: `struct smbdirect_module_state`, `smbdirect_globals`, cleanup wrappers `smbdirect_socket_schedule_cleanup*()`, and prototypes for socket/connection/device entry points.
- Dependencies: public UAPI-ish `linux/smbdirect.h`, local `pdu.h` and `socket.h`, Linux mutex/workqueue infrastructure.
- Integration role: binds the subsystem together: module-global workqueues/device list live here, and nearly every `.c` file includes it.
- Risks: cleanup helpers are macro-heavy and hide status forcing/logging side effects; callers must understand they may queue asynchronous teardown.
- Study notes: read this after `socket.h`; it shows which functions are the real subsystem surface versus private per-file helpers.
