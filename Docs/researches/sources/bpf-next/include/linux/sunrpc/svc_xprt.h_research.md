# Research: sources/bpf-next/include/linux/sunrpc/svc_xprt.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svc_xprt.h`
Purpose: abstraction layer for server transports. Important symbols/config: `struct svc_xprt_ops`, `svc_xprt_class`, `svc_xpt_user`, `svc_xprt`, flag bits (`XPT_*`), helper accessors for addresses/ports, and transport registration/creation/close APIs. Dependencies/integration: sits between `svc.h` and concrete transports such as sockets and RDMA. Risks/study notes: temporary connection validity accounting (`XPT_TEMP`/`XPT_PEER_VALID`) changes service tmp-connection counts; user callbacks race with close/free and require registration discipline.
