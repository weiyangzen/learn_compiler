# Research: sources/bpf-next/include/xen/interface/io/pvcalls.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/pvcalls.h`
Purpose: socket-oriented para-virtual calls interface with a flex data ring and a fixed request/response control ring. Important symbols are `XENBUS_FUNCTIONS_CALLS`, `struct pvcalls_data_intf`, `PVCALLS_*` commands, `struct xen_pvcalls_{request,response}`, and `DEFINE_RING_TYPES(xen_pvcalls, ...)`; dependencies are `linux/net.h`, `ring.h`, and `grant_table.h`. Risks/study notes: ABI leaks Linux socket-domain/type/protocol concepts, dummy union members are used to stabilize structure size across architectures, and connect/accept requests bootstrap additional grant-ref/event-channel data paths.
