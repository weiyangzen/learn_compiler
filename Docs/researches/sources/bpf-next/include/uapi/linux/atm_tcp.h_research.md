# Research: sources/bpf-next/include/uapi/linux/atm_tcp.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atm_tcp.h`
- Purpose: ATMTCP encapsulation/control protocol definitions for tunneling ATM over TCP.
- Important symbols/configuration: `struct atmtcp_hdr`, control magic `ATMTCP_HDR_MAGIC`, control types `OPEN`/`CLOSE`, `struct atmtcp_control`, interface ioctls `SIOCSIFATMTCP`, `ATMTCP_CREATE`, `ATMTCP_REMOVE`.
- Dependencies/integration: depends on ATM socket/QoS/address structs and opaque kernel pointer type `atm_kptr_t`.
- Risks: mixed host/network byte order conventions are explicitly split between header and command payload; consumers must respect that boundary.
- Study notes: comments include a compact field-usage matrix; that is the fastest way to understand message directionality.
