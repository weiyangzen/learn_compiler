# Research: sources/bpf-next/include/linux/intel-ish-client-if.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel-ish-client-if.h`
Purpose: public client-driver interface for Intel ISH/ISHTP devices.  
Important symbols: client/driver state enum, `struct ishtp_cl_driver`, message/request-block structs, driver registration, event callback registration, client allocation/link/connect/send APIs, ring sizing, state accessors, and device-data helpers.  
Dependencies/integration: couples ISHTP bus-style client drivers to firmware clients and host transport; spans DMA, logging, reset, workqueues, and connection management.  
Risks/study notes: interface is broad and stateful; correct sequencing of allocate/link/connect/destroy/unlink/free is critical, and connection-state transitions are externally visible.
