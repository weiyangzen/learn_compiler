# Research: sources/bpf-next/include/uapi/linux/tipc.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tipc.h`
Purpose: TIPC socket-layer userspace ABI. Important symbols: socket/service/range address structs, `sockaddr_tipc`, service types/scopes, subscription/event structs, socket options, group API, bearer/link ioctl structs, AEAD key helper, and deprecated address macros/functions; depends on `<linux/types.h>` and `<linux/sockios.h>`. Integration role: full addressing, subscription, socket-option, and auxiliary ioctl vocabulary for TIPC applications. Risks/study: modern and deprecated address models coexist, several structs are embedded in ancillary data or ioctl payloads, and helper macros/functions encode address bitfields directly.
